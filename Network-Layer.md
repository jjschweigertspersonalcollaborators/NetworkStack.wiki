# Network Layer

## Background


## Protocol


## Structure


## Topology

The topology is used to describe the network at a high level in terms of its layout. Some topology layouts include **Bus, Ring, Star (Hub-and-Spoke), Mesh, and Tree** as well as hybrid topologies.

### Bus

Each node on the network is directly connected to a common half duplex link called a bus. Each node will receive all network traffic and all traffic has equal transmission priority.

[[/media/bustopology.png|alt=BusTopology]]

<br>

### Ring

Using a directed acyclic graph, each node is connected to the next node with the last node being connected to the first node.

[[/media/ringtopology.png|alt=RingTopology]]

<br>

### Star

All nodes on the network are connected to a central hub through a single cable.

[[/media/startopology.png|alt=StarTopology]]

<br>

### Mesh

All network nodes are connected to each other using n(n-1)/2 physical channels to link n devices

[[/media/meshtopology.png|alt=MeshTopology]]

<br>

### Tree

Following a standard tree structure, this topology consists of a tree root node and children nodes, each child node has a parent. Leaf nodes have no children and only have a parent.

[[/media/treetopology.png|alt=TreeTopology]]

<br>