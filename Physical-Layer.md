# Physical Layer

## Background
This layer provides the physical and structural means for transmitting and receiving raw bits as signals. At this layer, the representation of bits is converted into signals of varying types. Two common signal types are electromagnetic and optical signals, but signals can be of many other types. This layer primarily consists of transmission like devices such as repeaters, cables, hubs, NIC's, and connectors.

## Analog Vs. Digital Signals
Analog signals are continuously flowing signals where there are potentially an infinite number of possible values. These signals are error-prone due to noise over extended distances. Digital signals are discrete signals which mean they are not continuous, this is due to the fact that they are a result of quantizing the analog signal over a discrete period. This also means they have a discrete number of possible values due to the fact the signal is quantized. Digital signals are also less error prone over longer distances than analog. Generally, we would not care much if some signal was lost in an analog signal, however, if any information is lost for a discrete signal, this can have dire consequences on the receiving end.

## Cables

### Coaxial
A single copper conductor with a braided metal shield and a plastic insulation layer. Resistant to signal obstruction and can carry a signal further between network devices than a twisted pair (Ethernet) cable. Coaxial cables come in thin and thick types.

### Twisted Pair
Twisted pair cables can be either shielded or unshielded. The primary difference is that a shielded twisted pair cable is guarded against electromagnetic interference. The cables are twisted together to reduce noise and crosstalk. These cables consist of 4 pairs of 2 twisted cables and can be configured for different use cases.

### Telephone Cable
A telephone cable is generally unsuitable for data intensive transfers as this cable was designed with voice communication in mind, hence it has very low bandwidth. These cables do not require twisting and are not primarily concerned with signal loss.

## Ethernet Cable
Ethernet cables today consist of 4 pairs of 2 twisted copper wire pairs. The TIA-568A and TIA-568B standards are used to determine the pinout of a cable depending on the configuration the cable is using (Straight-Through or Crossover). Crossover cables are used when two ethernet devices need to communicate directly and do not require a "middle man". As you will see from the pinout, if you were to use a straight-through wiring configuration, the devices would be trying to talk on the same line as well as listen on the same line. With a crossover, one end is transmitting on a line while the other is receiving on that line.

### T568B Standard

When looking at a network port face on, we will number the pins from left to right as 0 - 7.

[[/media/rj45-connector.png|alt=EthernetPortPinout]]

Using the **TIA 568B** standard we have the following pintout for a **straight-through** cable configuration

| Pin Number | Color Code | Signal (10/100) | Signal (10/100/1000) |
| ---------- | ---------- | --------------- | -------------------- |
| 0 | Orange-White | Tx + | TP1 + |
| 1 | Orange | Tx - | TP1 - |
| 2 | Green-White | Rx + | TP2 + |
| 3 | Blue | Unused | TP3 - |
| 4 | Blue-White | Unused | TP3 + |
| 5 | Green | Rx - | TP2 - |
| 6 | Brown-White | Unused | TP4 + |
| 7 | Brown | Unused | TP4 - |

And for a **crossover** cable configuration

| Source Pin Number | Destination Pin Number | Color Code | Source Signal (10/100) | Destination Signal (10/100) | Source Signal (10/100/1000) | Destination Signal (10/100/1000) |
| ----------------- | ---------------------- | ---------- | ---------------------- | -------------------- | ---------------------- | -------------------- |
| 0 | 2 | Orange-White | Tx + | Rx + | TP1 + | TP1 - |
| 1 | 5 | Orange | Tx - | Rx - | TP1 - | TP2 - |
| 2 | 0 | Green-White | Rx + | Tx + | TP2 + | TP1 + |
| 3 | 7 | Blue | Unused | Unused | TP3 - | TP4 - |
| 4 | 6 | Blue-Whtie | Unused | Unused | TP3 + | TP4 + |
| 5 | 1 | Green | Rx - | Tx - | TP2 - | TP1 - |
| 6 | 4 | Brown-White | Unused | Unused | TP4 + | TP3 + |
| 7 | 3 | Brown | Unused | Unused | TP4 - | TP3 - |


## Bit Representation
When transmitting bits, the bits are converted to another representation depending on the device which will be transmitting them. Common transmission devices use either electrical or optical signals (fiber optics).

### Electrical Signals
To represent a bit as 0 or 1 the electrical signal needs a way to differentiate between the two states. This can be achieved by varying the voltage of the signal and deciding which voltage levels correspond to which bit states. Two possible types of transmission include **Current State Modulation** and **Transition Modulation**. Because a sender and receivers clocks are synchronized via the preamble in an ethernet frame, we assume a synchronized clock when discussing these concepts.

### Current State Modulation

If the new voltage level is 0 volts, then this is interpreted as a 0. If the new voltage level is +/- the required voltage level, lets say 5 volts, then that is interpreted as a 1.

### Transition Modulation

If no voltage level change has occured on each clock cycle, then the bit is interpreted as 0. If a voltage level change occurs i.e. 0 to +5, +5 to -5, -5 to 0, etc, then the bit is interpreted as a 1.

## Topology

The topology is used to describe the network at a high level in terms of it's layout. Some topology layouts include **Bus, Ring, Star (Hub-and-Spoke), Mesh, and Tree** as well as hybrid topologies.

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

## Bit Synchronization

To synchronize the sending/receiving of bits, there are two types of communication that can occur.

### Asynchronous

Start/stop byte(s) are used to indicate when a transmissions start and end when being received. The sender will pack in this byte and the receiver will know what this byte means

### Synchronous

Communication is synchronized by a reference clock which both sender and receiver will sync with.

## Bandwidth

The theoretical number of bits per second a medium could transfer data. Throughput is the transfer speed in reality and is effected by many things including latency. There is also a Cisco term called Goodput which is the throughput minus the traffic overhead.

### Broadband

The bandwidth is divided into separate channels but only a single channel is active at any given time. As an example, cable television offers a broad range of channels to pick from, however, you will only access the channels one at a time and not all at once. Another example is a multi lane highway, if we had all of the space but only allowed a single line of cars this would not utilize the full space of the highway. Dividing the highway up into lanes allows multiple vehicles to travel, even at different paces, on the same highway.

### Baseband

Unlike broadband, nothing is divided up and the entire bandwidth is used to transmit and receive data.

## Multiplexing

A few methods to multiplex a cable

### Time Division Multiplexing (TDM)

Each session takes turns using time slots to share the medium between all users. Division of time doesnt have to be equal among the sessions, a so called jagged time topology can be used. For baseband, this means that at any given time a session is using the full bandwidth of the cable.

### Statistical Time Division Multiplexing (StatTDM)

Dynamically allocates time slots on an as needed basis instead of static allocation

### Frequency Division Multiplexing (FDM)

As with broadband, the medium is divided into various channels based on frequencies and each session is transmitted over a different channel.

## Hardware

Some pieces of hardware associated with the physical layer

### Cables

 

### Devices

