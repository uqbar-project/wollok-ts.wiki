# Table of Content

* [Intro](#Intro)
* [Evaluation State](#Evaluation-State)
  * [Runtime Objects](#Runtime-Objects)
  * [The Two-Stack Model](#The-Two-Stack-Model)
* [Instructions](#Instructions)
  * [LOAD](#LOADname)
  * [STORE](#STOREname-lookup)
  * [PUSH](#PUSHid)
  * [POP](#POP)
  * [PUSH_CONTEXT](#PUSH_CONTEXTexceptionHandler)
  * [POP_CONTEXT](#POP_CONTEXT)
  * [SWAP](#SWAP)
  * [DUP](#DUP)
  * [INSTANTIATE](#INSTANTIATEmodulefullyqualifiedname-innervalue)
  * [INHERITS](#INHERITSmoduleFullyQualifiedName)
  * [JUMP](#JUMPamount)
  * [CONDITIONAL_JUMP](#CONDITIONAL_JUMPamount)
  * [CALL](#CALLmessage-arity-lookupstart)
  * [INIT](#INITarity-lookupstart-optional)
  * [IF_THEN_ELSE](#IF_THEN_ELSEthenHandler-elseHandler)
  * [TRY_CATCH_ALWAYS](#TRY_CATCH_ALWAYSbody-catchHandler-alwaysHandler)
  * [INTERRUPT](#INTERRUPTinterruption)
  * [RESUME_INTERRUPTION](#RESUME_INTERRUPTION)
* [Natives](#Natives)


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

Raising an interruption is the only way to remove a Frame from the Stack Frame and it needs to be explicitly done. An evaluation with a Top Frame with no pending instructions to execute will **not** automatically drop the Frame and it's considered **stuck**.

The possible interruptions are:
- `return`: A frame might raise a Return interruption to finalize a method evaluation. This interruption often carries the method's return value to the sender's Frame.
- `result`: Used by frames created for giving a separate scope to a local evaluation (e.g. a frame created for each section of an if-then-else clause, where new variables should be scoped locally but a return statement would exit the parent context).
- `exception`: Any frame could use this interruption to throw an exception and search for an appropriate handler.

# Instructions

The **compile** process turns any sequence of `Sentence`s into smaller pieces called **Instructions**. All methods, programs and test bodies need to become a list of instructions before they can be run. Each step of evaluation consumes and perform a single instruction, causing some effect on the Evaluation State (usually on the current Top Frame). Wollok Instructions are similar to other languages' bytecode instructions but, since they are not actually compiled to bytes, we can have some higher level ones that other languages replace with conditional jumps and gotos.

The complete list of Instructions is as follows:

---

### LOAD(name)
Reads the local of the given `name` from the current frame's context and pushes it in its operand stack.

![LOAD](https://drive.google.com/uc?authuser=0&id=18RFFD6BFWKRqEJtg2rT_OFBHWmmuw0hZ&export=download)

If there is no local with the given name in the current frame's context, the parent contexts are searched, selecting the closest local with such name.

![LOAD](https://drive.google.com/uc?authuser=0&id=1UXGRU0Syzx97IwuZmmAVcZXLiiszfdnN&export=download)

If no local with the given name can be found in the entire context hierarchy an *EvaluationError* is raised.

---

### STORE(name, lookup)
Pops the top of the current frame's operand stack and saves it as the given `name` on its context.

If there is no local with the given name in the current frame's context and `lookup` is set to `true`, the rest of the context hierarchy is searched, selecting the closest local with such name.

![STORE](https://drive.google.com/uc?authuser=0&id=1GaJ8o_h7ZiYYNEbkGwsSXBc_opeUadFs&export=download)

If no local with the given name can be found in the entire context hierarchy or `lookup` is set to `false` a new local is created with the given `name` on the current Top Frame.

![STORE](https://drive.google.com/uc?authuser=0&id=1zRpxKzRiqvxZe7zDwXwPtmMemIi4kmp4&export=download)

---

### PUSH(id)
Pushes the given `id` to the current frame's operand stack.

![PUSH](https://drive.google.com/uc?authuser=0&id=1o7NeaRZyy8n1w5auyVzbWgVOCtgDMOBx&export=download)

---

### POP
Pops and discards the top of the current frame's operand stack.

![POP](https://drive.google.com/uc?authuser=0&id=1fR0etNGlqTKTE5tsMrytr7cKnDNBDPGU&export=download)

---

### PUSH_CONTEXT(exceptionHandler)
Creates a new context and sets it as the current frame's context. The new context will be a direct child of the previous context.

![PUSH_CONTEXT](https://drive.google.com/uc?authuser=0&id=1RY3iDwUueKmhktcUPALr197zFdU8waqP&export=download)

---

### POP_CONTEXT
Pops and discards the current frame's context and replaces it with its parent. The root context can't be popped.

![POP_CONTEXT](https://drive.google.com/uc?authuser=0&id=1hq2EjHiTEfln0kKVW54MgzcNVkawlCZA&export=download)

---

### SWAP
Pops the two topmost entries of the current frame's operand stack and pushes them back in the opposite order.

![SWAP](https://drive.google.com/uc?authuser=0&id=1eQtxJJmfUr1x4S6YkJvq-HtYSgddHuo1&export=download)

---

### DUP
Pops the topmost entry of the current frame's operand stack and pushes it back twice.

![DUP](https://drive.google.com/uc?authuser=0&id=1c8n9BqtAS45Gp4zzfFNi_BTEyIFHbPkG&export=download)

---

### INSTANTIATE(moduleFullyQualifiedName, innerValue?)
Creates an uninitialized instance of the module with the given `moduleFullyQualifiedName` and pushes a reference to it into the current frame's operand stack.

![INSTANTIATE](https://drive.google.com/uc?authuser=0&id=1LNSrnzyvlFEgFg3e-WfbaT-dGRaxAB0E&export=download)

If an `innerValue` is provided, it's used as the newly created RuntimeObject inner value.

It's important to note that this instruction only creates the structure for the instance but does not trigger the initialization process, so any non-primitive types that require to evaluate constructors or variable initialization will need to do so with the `INIT` instruction. 

---

### INHERITS(moduleFullyQualifiedName)
Pops an object reference from the current frame's operand stack and pushes back a boolean reference indicating whether the referenced object inherits from the module with the given `moduleFullyQualifiedName`.

![INHERITS](https://drive.google.com/uc?authuser=0&id=1Di_m4wznwcjpEqJKkmOHwZgRo8Y79iT9&export=download)

---

### JUMP(amount)
Skips the following `amount` of instructions.

![JUMP](https://drive.google.com/uc?authuser=0&id=1jfIh2SZMU7lUlQ1KYuwRKKdoog200KTr&export=download)

If the `amount` provided is negative the last `amount` instructions (including the current one) are set to be re-evaluated. Beware of this use, since without special handling this will cause an infinite loop.

---

### CONDITIONAL_JUMP(amount)
Pops a boolean reference from the current frame's operand stack and, if it's a reference to `true`, skips the following `amount` of instructions.

![CONDITIONAL_JUMP](https://drive.google.com/uc?authuser=0&id=10pYtIeC4pvPjVeB-PiocZMNlqK1WwCTw&export=download)

If the popped operand is not a boolean reference an *EvaluationError* is raised.

If the `amount` provided is negative the last `amount` instructions (including the current one) are set to be re-evaluated. Beware of this use, since without special handling this will cause an infinite loop.

---

### CALL(message, arity, lookupStart?)
Pops `arity` amount of arguments in reverse order and an extra object reference (to act as receiver) from the current frame's operand stack and sends the given `message` to it. This implies pushing a new Frame to the frame stack associated to a new context (child of the receiver's context) where arguments are saved as locals with the corresponding parameters names.

![CALL](https://drive.google.com/uc?authuser=0&id=1H8b5M3l-pzOzj6-ayXCMJW89fbTG1Ktt&export=download)

Notice that new Frames are only created for **non native** methods. Native functions will be executed on the current frame as is and shall manually create any new frame or context as needed.

The **method lookup** process will start on the module named `lookupStart` if provided, and default to the receiver's own module if not. After the method lookup process takes place the new Frame is set to execute the sequence of instructions compiled from its Body, or, if no method was found, a synthetic sequence of instructions to send the `messageNotUnderstood` message to `self`.

---

### INIT(arity, lookupStart, optional)
Pops `arity` amount of arguments in reverse order and an extra object reference from the current frame's operand stack and evaluates the corresponding **constructor** on it. This implies pushing a new Frame to the frame stack associated to a new context (child of the receiver's context) where arguments are saved as locals with the corresponding parameters names.

![INIT](https://drive.google.com/uc?authuser=0&id=1e6nxt6AFLaP0DIgeuT74-IQxZ2CRkcZI&export=download)

The **constructor lookup** process will start on the module named `lookupStart` if provided, and default to the receiver's own module if not. After the method lookup process takes place the new Frame is set to execute the sequence of instructions compiled from its Body. If no constructor was found an *EvaluationError* is raised unless the `optional` parameter is set to `true`.

Notice that calling this instruction to evaluate an instance's constructor will also recursively evaluate all base constructors inherited from the superclasses.

---

### INIT(arity, lookupStart, optional)
Pops `arity` amount of arguments in reverse order and an extra object reference from the current frame's operand stack and evaluates the corresponding **constructor** on it. This implies pushing a new Frame to the frame stack associated to a new context (child of the receiver's context) where arguments are saved as locals with the corresponding parameters names.

The **constructor lookup** process will start on the module named `lookupStart` if provided, and default to the receiver's own module if not. After the method lookup process takes place the new Frame is set to execute the sequence of instructions compiled from its Body. If no constructor was found an EvaluationError is raised unless the `optional` parameter is set to `true`.

If `initFields` is `true`, the initialization will also perform the initialization of all fields **local and inherited**. This takes place **before** any constructor code is evaluated and should only be done once in each object's lifetime.

![INIT](https://drive.google.com/uc?authuser=0&id=1e6nxt6AFLaP0DIgeuT74-IQxZ2CRkcZI&export=download)


### IF_THEN_ELSE(thenHandler, elseHandler)
Pops a boolean reference from the Operand Stack and executes the `thenHandler` sequence of instructions if it's value is `true` and the `elseHandler` sequence if its `false`. If the popped reference is not boolean an EvaluationError is raised.

Evaluating the handlers requires marking the current Top Frame for resuming `result` interruptions and pushing a new Frame to the Frame Stack.

![IF_THEN_ELSE](https://drive.google.com/uc?authuser=0&id=1XuIFWaAo5LA1BtyOjH4BlBGa8ltveWVZ&export=download)

### TRY_CATCH_ALWAYS(body, catchHandler, alwaysHandler)
This instructions marks the current frame to resume `result` interruptions and pushes three new Frames to the FrameStack:
- The first one is marked to resume **all** interruptions and is used to evaluate the `alwaysHandler` sequence of instructions.
- The second one is marked to resume `exception` interruptions and is used to evaluate the `catchHandler` sequence of instructions.
- The third one is used to evaluate the `body` sequence of instructions.

The received handlers should make sure that the `catchHandler` is always evaluated on exceptions and the `alwaysHandler` is always evaluated, no matter what.

![TRY_CATCH_ALWAYS](https://drive.google.com/uc?authuser=0&id=1RLC-C9S5s-LM1tsk6H5WNYScqy1S6ZO2&export=download)

### INTERRUPT(interruption)
Pops a reference from the Operand Stack and triggers the interruption process for the given `interruption`. 

Starting with the current Top Frame, frames will be popped from the Frame Stack until one marked to resume the `interruption` is found. That Frame is then unmarked for the `interruption` and resumes executing.
The popped reference is then pushed on the new Top Frame's Operand Stack.

![INTERRUPT](https://drive.google.com/uc?authuser=0&id=1mvqLWwiWz1OvcJykNcKI-SNMrsHqNSzj&export=download)

### RESUME_INTERRUPTION
This instruction can only be executed on a frame marked to resume **all interruptions but one**. A reference is popped from the Operand Stack and the interruption process is triggered for the single currently unmarked interruption.

Starting with the current Top Frame, frames will be popped from the Frame Stack until one marked to resume the selected interruption is found. That Frame is then unmarked for the interruption and resumes executing.
The popped reference is then pushed on the new Top Frame's Operand Stack.

![RESUME_INTERRUPTION](https://drive.google.com/uc?authuser=0&id=13ws4NcTdnG6w1bLTeH4-KYi5O3_Z84eP&export=download)

# Natives
Wollok methods defined as `native` require primitive implementations written in the host language. These implementations need to be provided to the interpreter in order to successfully evaluate most code.

In Wollok-TS, native implementations are modeled as functions with the following type:

```ts
type NativeFunction = (self: RuntimeObject, ...args: (RuntimeObject | undefined)[]) => (evaluation: Evaluation) => void
```

These functions are expected to be provided within a TS object replicating the package structure of the owner. So, for example, a native method `m` for the class `package.subpackage.C` should be represented as the following structure:

```ts
{
  package: {
    subpackage: {
      C: {
        m: <place m primitive here>
      }
    }
  }
}
```

When a native method is called, the receiver and arguments are popped from the Operand Stack (as usual) and the native function is evaluated with those instances and the Evaluation State. The Native Function can then perform any transformation required on the Evalutuation.

Notice that natives are executed on the message caller's Frame (instead of a new Frame, as any other calls) so, if the native resolution requires an isolated scope it should manually create one.

An implementation for the *Wollok Runtime Environment*'s native methods can be found in the `/wre` folder of the project sources.

# [[TODO]]
These topics are still very experimental and needs a bit of refactor on the code. Will expand this article once the interface stabilizes, but the tests are good source information for the current implementation.
- *setting up an evaluation for running stuff*
- running a program
- running tests
- *step and debugging (actual evaluation interface)*
