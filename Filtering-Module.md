# Filtering Module

The Filtering module is in charge of finding segments in the document that contain outputs. There are 2 main components: The search variable set automaton and the segment identificator. This module is defined in `src/rematch/filtering_module`.

## Search variable set automaton

The search NFA is used by the segment identificator to find segments that contain outputs. This automaton contains a vector of states, and each of the states has only filter transitions. It is defined in `search_variable_set_automaton/nfa/search_nfa.hpp`.

This automaton is built from the logical VA. The states and the filter transitions are copied, epsilon transitions and the captures transitions are removed.

The search DFA is the deterministic search NFA. Each state of the search DFA is a vector of search NFA states. The `next_state` function is part of the light search algorithm, and the state obtained has the getter functions `subset`, `ends` and `accepting`.

## Segment identificator

The segment identificator is the object that executes the automaton according to the light search algorithm presented in the paper. It is defined in `segment_identificator.hpp`.
