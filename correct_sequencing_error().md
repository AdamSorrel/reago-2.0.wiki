This function is exploring a given subgraph with the aim of correcting random sequencing errors. 

## Input arguments: 
- subgraph : a [weakly connected](https://en.wikipedia.org/wiki/Connectivity_(graph_theory)) subgraph as determined by networkX package and [weakly_connected_components()](https://networkx.readthedocs.io/en/v1.11/reference/generated/networkx.algorithms.components.weakly_connected.weakly_connected_components.html) method. 
- db : redis database handle
- ratio : to be determined

## Function overview

1. If subgraph consists of only 1 node (sequence), no error correction can be performed. The function is terminated. 
2. Setting up data collectors. 
   * 2.1. alignment_to_starting_node : a dictionary 
   * 2.2. starting_nodes : a list to be filled with starting nodes (step 3).
   * 2.3. visited : a set of visited nodes (step 4.1.1). 
3. Looping over all nodes in the subgraphs and retrieving 'starting_nodes' (nodes that have no predecessors). 
4. Looping over starting_nodes list. For each starting_node:
   * 4.1. Starting a crawler through the network using a queue. 
     * 4.1.1. Queue is initiated with the current starting_node. Visited nodes are logged in a 'visited' list. If node have already been visited the current queue loop is skipped. 
     * 4.1.2 A list of starting_node successors are retrieved and appended to the queue. 
       * 4.1.2.1 Looping over the list of successors and retrieving overlap of current and the next node. 