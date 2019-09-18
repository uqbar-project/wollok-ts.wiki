# Intro

The **Interpreter** provides a set of tools to perform the evaluation of Wollok code. It can be used to build an **Evaluation State** from a **final stage `Environment` node** and use it to execute a *Program*, run a *Test* or evaluate any *Sentence*, either atomically or step-by-step.

In order to evaluate a *Sentence*, it is first necessary to compile its nodes into **Pseudo-Bytecode** that can be interpreted to perform changes on the evaluation state. This is done so to have a smaller granularity on the evaluation process, which is a requirement for step-by-step debugging.

Following is a summary of the main abstractions and concepts involved in this process.


# Evaluation State

An *Evaluation State* (or just `Evaluation`) is the main data structure used by the Interpreter. It represents the current state of an execution, along with all the runtime and static information to perform it.

The Evaluation contains the **Environment** its based on, a list (indexed by id) of all the **Runtime Objects**, and the **Frame Stack**.

Due to performance reasons, the evaluation and many of its sub-structures, are **stateful mutable objects** and most operations on it are destructive, so special care should be taken of making a copy of any instance which state is meant to be preserved.

## Runtime Objects

**`RuntimeObject`s** are, as the name implies, runtime representations of objects. An Evaluation contains one RuntimeObject for every Singleton and Class instance used on the execution. These have an unique `id`, a map of *fields* to track their current inner state and, sometimes, an `innerValue` used to store primitive inner representations (such as *TypeScript Numbers* for instances of `wollok.lang.Number`).

Although most RuntimeObjects are generated as result of calling a Class constructor, some others need to be created as part of the Evaluation initialization (such as the named Singleton instances and special objects like `null`) and many are built on demand (like numbers, strings and other literals).


## The Two-Stack Model

We implement a classic two-stack model in order to support the Object-Oriented *Call-and-Return* mechanics and allow for multiple level of contexts and variable scopes. The Evaluation contains a stack of **Frames**, each one representing an evaluation context with its own local variables. To put it simply, when a new evaluation context is required (for example, when an object sends a message) a new Frame is added to the stack, set up with all the required local info (like, the `self` meta-variable and all the method parameters). Since only the top Frame gets executed, this effectively freezes all other contexts until the new one finishes or gets **interrupted**, at which point the control is returned to a Frame below.

Within each Frame there is a second stack, named **Operand Stack**, that contains **RuntimeObject's ids** and is used as a state buffer to communicate **Pseudo-Bytecode Instructions**. It's common that an instruction will push operands to the Operand Stack for other future instruction to use.

Finally, Frames also have a set of flags for **Resuming Interruptions**. When a Frame is suspended to give place to another, the foremost is usually marked with resume flags that state what interruptions its able to resume. If an interruption occurs, frames are popped and discarded from the Stack Frame until one able to resume it is found.

The possible interruptions are:
- `return`: A frame might raise a Return interruption to finalize a method evaluation. This interruption often carries the method's return value to the sender's Frame.
- `result`: Used by frames created for giving a separate scope to a local evaluation (e.g. a frame created for each section of an if-then-else clause, where new variables should be scoped locally but a return statement would exit the parent context).
- `exception`: Any frame could use this interruption to throw an exception and search for an appropriate handler.

# Instructions

The **compile** process turns any sequence of `Sentence`s into smaller pieces called **Instructions**. All methods, programs and test bodies need to become a list of instructions before they can be run. Each step of evaluation consumes and perform a single instruction, causing some effect on the Evaluation State (usually on the current Top Frame). Wollok Instructions are similar to other languages' bytecode instructions but, since they are not actually compiled to bytes, we can have some higher level ones that other languages replace with conditional jumps and gotos.

The complete list of Instructions is as follows:


### LOAD
![LOAD](https://drive.google.com/uc?authuser=0&id=18RFFD6BFWKRqEJtg2rT_OFBHWmmuw0hZ&export=download)

### STORE
![STORE](https://drive.google.com/uc?authuser=0&id=1zRpxKzRiqvxZe7zDwXwPtmMemIi4kmp4&export=download)

### PUSH
![PUSH](https://drive.google.com/uc?authuser=0&id=1fR0etNGlqTKTE5tsMrytr7cKnDNBDPGU&export=download)

### GET
![GET](https://drive.google.com/uc?authuser=0&id=1FBMzT-gFyCTDRyA5_zik11FWGR_1vKfU&export=download)

### SET
![SET](https://drive.google.com/uc?authuser=0&id=17DN3VF0NNFYu-BMXOxRGIRSPBULJ9AXY&export=download)

### SWAP
![SWAP](https://drive.google.com/uc?authuser=0&id=1eQtxJJmfUr1x4S6YkJvq-HtYSgddHuo1&export=download)

### DUP
![DUP](https://drive.google.com/uc?authuser=0&id=1c8n9BqtAS45Gp4zzfFNi_BTEyIFHbPkG&export=download)

### INSTANTIATE
![INSTANTIATE](https://drive.google.com/uc?authuser=0&id=1LNSrnzyvlFEgFg3e-WfbaT-dGRaxAB0E&export=download)

### INHERITS
![INHERITS](https://drive.google.com/uc?authuser=0&id=1Di_m4wznwcjpEqJKkmOHwZgRo8Y79iT9&export=download)

### CONDITIONAL_JUMP
![CONDITIONAL_JUMP](https://drive.google.com/uc?authuser=0&id=10pYtIeC4pvPjVeB-PiocZMNlqK1WwCTw&export=download)

### CALL
![CALL](https://drive.google.com/uc?authuser=0&id=1H8b5M3l-pzOzj6-ayXCMJW89fbTG1Ktt&export=download)

### INIT
![INIT](https://drive.google.com/uc?authuser=0&id=1e6nxt6AFLaP0DIgeuT74-IQxZ2CRkcZI&export=download)

### IF_THEN_ELSE
![IF_THEN_ELSE](https://drive.google.com/uc?authuser=0&id=1XuIFWaAo5LA1BtyOjH4BlBGa8ltveWVZ&export=download)

### TRY_CATCH_ALWAYS
![TRY_CATCH_ALWAYS](https://drive.google.com/uc?authuser=0&id=1RLC-C9S5s-LM1tsk6H5WNYScqy1S6ZO2&export=download)

### INTERRUPT
![INTERRUPT](https://drive.google.com/uc?authuser=0&id=1mvqLWwiWz1OvcJykNcKI-SNMrsHqNSzj&export=download)

### RESUME_INTERRUPTION
![RESUME_INTERRUPTION](https://drive.google.com/uc?authuser=0&id=13ws4NcTdnG6w1bLTeH4-KYi5O3_Z84eP&export=download)

#[[TODO]]

- step and debugging (actual evaluation interface)

- natives
