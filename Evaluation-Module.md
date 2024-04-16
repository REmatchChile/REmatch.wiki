# Evaluation Module

The Evaluation module is in charge of evaluating the extended VA. The algorithm class is used to evaluate it using the deterministic extended VA. It also uses the ECS and the enumerator to obtain the mappings. This module is defined in `src/rematch/evaluation`.

The algorithm class has 2 subclasses: finditer algorithm and findone algorithm.

## The algorithm

The algorithm is defined in `algorithm_class.hpp`. The algorithm first check if there is an output to enumerate in the enumerator. If not, then it reads the document.

In the evaluation, the algorithm does the following for each of the characters in the document:

- Computes all the deterministic extended VA states in the `evaluate_single_character` function.
- For each of the states reached:
  - It obtains a node from the ECS, which can be (i) the same node of the current state if there isn't any variable markers or (ii) an extend node if there is a variable marker in the transition.
  - It links the node to the state reached.
  - If the state reached is an accepting state, then the state is stored in the `reached_final_states_` member.

Since the algorithm uses the early output optimization, when an accepting state is reached, the algorithm adds its the node to the enumerator.

After evaluating, it calls the `next` function of the enumerator to enumerate the results.

There are 2 subclasses of the algorithm class. Each of them overrides the `update_output_nodes` function, which is in charge of linking the nodes to the reached states on every iteration.

### Finditer algorithm

The `FinditerAlgorithm` is the algorithm used when the `finditer` function is called. The purpose of this algorithm is to return all the matches present in the document. In the `update_output_nodes`, there are 2 cases:

- The reached state has not been visited in the current iteration: In this case, the node obtained is linked directly to reached state.
- The reached state has been visited in the current iteration: In this case, the ECS creates a union connected to 2 child nodes, the node recently obtained and the node already linked to reached state. The union node is then linked to the reached state.

This way, the ECS mantains the output from every run that reaches the same state when reading the current character.

### Findone algorithm

The `FindoneAlgorithm` is the algorithm used when the `findone` function is called. Since the algorithm expects to return only one output, it does not need to store every run. So, in the `update_output_nodes` function, there are 2 cases:

- The reached state has not been visited in the current iteration: In this case, the node obtained is linked directly to reached state.
- The reached state has been visited in the current iteration: In this case, the reached state is not updated with the new node, so that only the previous run remains valid.

This way, the ECS stores only the nodes needed to return a single output.

## Pin/unpin

For the node manager to be able to recycle nodes, every node has a reference count. The reference count starts at 0 and it increases when the node is linked to an extended VA state or when other node in the ECS has a reference to it. The algorithm calls the `pin_node` and `unpin_node` functions when the node is being used by state or when it is no longer used.

In the `update_output_nodes` function, if the reached state has not been visited, then the node is linked and pinned. Otherwise, the node already linked is unpinned and the union node is pinned.

At the end of the `update_sets` function, the node linked to the current state is unpinned. That is because of the duplication of the automaton. On each iteration, the states in the run alternate, so the current state does not need a node, because that state won't be part of the current states in the next iteration.


The `create_root_node_to_enumerate` function creates the node on which the enumeration algorithm starts. First, the current final node stored in the algorithm is unpinned, so that the new final node can be stored. This node needs to be stored in the algorithm class so that its reference count is greater than 0 and it is not recycled. When creating the node, there are 2 cases:

- If there is only one reached final state, then the algorithm stores the node associated and there is no need to pin or unpin it since the reference used by the state is then used by the algorithm.
- If there is more than one final state, then the final node is the union of the nodes linked to the reached final states. The algorithm unpins the current final node and pins the union node. Since the final state is no longer used, the node linked to it is also unpinned.

Finally, in the `evaluate_single_character` function, if no transitions can be taken from the current state, then the node linked to the current state is unpinned. That is because that node won't generate any outputs.
