# Intro

The **Linking** phase of [[the Language Pipeline]] takes place after all nodes have been [[filled|Filler]] and combines them to form a single linked **[Environment](#Environment)**, where all nodes are uniquely identified and all **References** are traceable to their target node.

![linker](https://drive.google.com/uc?authuser=0&id=1HHoVx2HYtlWZPTCHclYUaL8cm5WsuNtZ&export=download)

# Purpose

Up to the *Linking* phase, the pipeline throughput might consist of many separate ASTs, obtained from parsing different files or manually generated. These ASTs might contain references to each other (e.g. a Class whose superclass is defined in another file), which means that **Reference**'s targets are undefined (or ambiguous) until those ASTs are put together. Isolated ASTs might also contain duplicated/redundant synthetic package definitions, created to represent folder structures, that need to be merged together to conform a consistent and unambiguous definition.

# Environment

The **Environment** is a synthetic node created by the *Linker* to serve as a container and single-entry-point to all the static definitions of a valid Wollok program. It contains all root-level **Packages** which guarantees that iterating its branches one passes through every single node in the static definition.

There is no syntax in Wollok for defining an Environment, which means that it can only be synthetically generated (usually, by the *Linker*).

# Linking Process

The *Linker* phase receives as input a set of isolated [[filled|Filler]] packages and, optionally, a previously existent *Environment*. The complete linking process can be summarized in the following general steps:

### Package Merging

![package merging](https://drive.google.com/uc?authuser=0&id=1bhNRyBA7GNCk0QDsj2Ahouv7xYPsxM9N&export=download)

### Identifier Assignation
  - node identity
### Scoping
  - How is a scope defined

# [[TODO]]
- updating an environment after linking (need-relink)