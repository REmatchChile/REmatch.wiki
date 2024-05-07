# REmatch wiki

This wiki explains the implementation of REmatch.

# Architecture overview

The architecture of REmatch is based on modules. Each subdirectory in the src directory represents a module as explained in the paper [REmatch: a novel regex engine for finding all matches](https://www.vldb.org/pvldb/vol16/p2792-vrgoc.pdf). The subdirectories are listed as follows:

- parsing contains the classes related to the [[Rewriting module]].
- filtering_module contains the classes related to the [[Filtering module]].
- output_enumeration contains the classes related to the [[Output module]].
- evaluation contains the classes related to the [[Evaluation module]] and the [[DET module]].

The following diagram shows the lifecycle of a query.

![architecture](images/architecture.svg)

# Summary

The lifecycle of a query is as follows:

- A user creates a Regex object. The REQL query is passed from the Regex to the Parser object in the Rewriting module.
- The Parser creates the logical VA, which is stored in the Regex object.
- The user passes a document through one of the Regex methods: `findone` or `finditer`. The Regex calls a mediator that is in charge of communicating the Evaluation module and the Filtering module.
- The Filtering module uses the logical VA to find segments of the document that contain outputs and passes them to the Evaluation module.
- The Evaluation module converts the logical VA to an extended VA.
- The Evaluation module contains the main algorithm. The algorithm takes a segment from the Filtering module and evaluates it using the DET module.
- As the algorithm reads the document, it adds nodes to the ECS in the Output module.
- When an output is found, the Output module creates the mapping by traversing the ECS.
- The output is returned to the mediator.
- The mediator returns the output to the user.
