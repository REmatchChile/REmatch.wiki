# Automata in REmatch

In REmatch, there are automata that are used in different modules. In this page, we describe the functionality of the main automata.

## Logical VA

The logical VA is the automaton created directly from the REQL query. It is defined in `src/rematch/parsing/logical_variable_set_automaton/logical_va.hpp`. This automaton contains a vector of states, and every state has 4 types of transitions:

- Filter transitions: This type of transition contains a CharClass which stores the characters that can be consumed when taking the transition.
- Capture transitions: This type of transition contains a code that represents the opening or closing of a variable.
- Epsilon transitions: These are just epsilon transitions.
- Anchor transitions: These transitions represent anchors from the query. There are 2 anchors implemented: start of document (`^`) and end of document (`$`).

The class has some functions to refine its structure: `remove_epsilon`, `trim`, `remove_captures` and `remove_useless_anchors`.

## Extended VA

The extended VA is the automaton that is executed. It is defined in `src/rematch/evaluation/extended_va/nfa/extended_va.hpp`. It contains a vector of states, and every state can have 3 types of transitions:

- Filter transitions: These transitions are similar to the logical VA's.
- Capture transitions: These transitions are similar to the logical VA's.
- Read capture transitions: These transitions are the union of the filter and capture transitions.

This automaton is built from the logical VA. The filter transitions and the captures transitions are copied, whereas the anchor transitions are replaced by filter transitions. Then, in the function `capture closure`, it join the codes of the capture transitions and merges them with the filter transitions. In this algorithm, the filter transitions and the capture transitions are removed, so that the final automaton contains only read capture transitions.

Finally, the `clean_for_determinization` does the following:

- `add_loop_to_initial_state` adds a loop to the initial state, so that a match can start from any position in the document.
- `duplicate` duplicates the automaton, so that a state cannot reach to itself in one transition.
- `relabel_states` reset the IDs of the states.
