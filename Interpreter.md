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

We implement a classic two-stack model in order to support the Object-Oriented *Call-and-Return* mechanics and allow for multiple level of contexts and variable scopes. The Evaluation contains a stack of **Frames**, each one representing an evaluation context with its own local variables. To put it simply, when a new evaluation context is required (for example, when an object sends a message) a new Frame is added to the stack, set up with all the required local info (like, the `self` meta-variable and all the method parameters). Since only the top Frame gets executed, this effectively freezes all other contexts until the new one finishes or gets **interrupted**.


- interruptions

#[[TODO]]

- step and debugging

- compile

- bytecode
  = { kind: 'LOAD', name: Name }
  | { kind: 'STORE', name: Name, lookup: boolean }
  | { kind: 'PUSH', id: Id }
  | { kind: 'GET', name: Name }
  | { kind: 'SET', name: Name }
  | { kind: 'SWAP' }
  | { kind: 'DUP' }
  | { kind: 'INSTANTIATE', module: Name, innerValue?: any }
  | { kind: 'INHERITS', module: Name }
  | { kind: 'CONDITIONAL_JUMP', count: number }
  | { kind: 'CALL', message: Name, arity: number, lookupStart?: Name }
  | { kind: 'INIT', arity: number, lookupStart: Name, initFields: boolean }
  | { kind: 'IF_THEN_ELSE', thenHandler: List<Instruction>, elseHandler: List<Instruction> }
  | { kind: 'TRY_CATCH_ALWAYS', body: List<Instruction>, catchHandler: List<Instruction>, alwaysHandler: List<Instruction> }
  | { kind: 'INTERRUPT', interruption: Interruption }
  | { kind: 'RESUME_INTERRUPTION' }

- evaluation

- natives

- Why destructive?