Welcome to the NetworkStack wiki!

This wiki will include background and relevant information needed to create this stack.


## Background

The [OSI (Open Systems Interconnection)](https://en.wikipedia.org/wiki/OSI_model) model is a 7 layer model which standardizes the communication functions of a telecommunication or computing system without regard to its underlying internal structure and technology.

The 7 layers (from lowest to highest level):
1. **Physical**
2. **Data Link**
3. **Network**
4. **Transport**
5. **Session**
6. **Presentation**
7. **Application**

Each layer serves the layer above it so each layer is coupled. For instance, the data link layer would not be able to function if not for the physical layer creating the physical connection. The physical layer serves the data link layer by responding to requests from the data link layer. The same process is followed all the way up the layer tree to the Application layer which, in the end, relies on the physical layer to service it's requests after going through the other layers.

You can break out the layers into categories, media and host layers.

## Media Layers
* **Physical** - Involves the transmission and reception of raw bit streams over a physical medium
* **Data Link** - Involves transmission and reception of data frames between two nodes connected by a physical layer
* **Network** - Involves the structure and management of a multi node environment involving multiple data links

## Host Layers
* **Transport** - Involves the transmission and reception of data segments between points in the network layer
* **Session** - Involves managing continuous exchange of information between two applications
* **Presentation** - Involves translating data between a networking service and an application
* **Application** - High level implementation running on a single node which may or may not need to communicate with other nodes.

## Protocols
|     Layer     |     Protocol      |
|:-------------:|:-----------------:|
| Physical      | Symbol            |
| Data Link     | Frame             |
| Network       | Packet            |
| Transport     | Segment, Datagram |
| Session       | Data              |
| Presentation  | Data              |
| Application   | Data              |