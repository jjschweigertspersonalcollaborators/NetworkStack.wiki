# Physical Layer

## Background
This layer provides the physical and structural means for transmitting and receiving raw bits as signals. At this layer, the representation of bits is converted into signals of varying types. Two common signal types are electromagnetic and optical signals, but signals can be of many other types. This layer primarily consists of transmission like devices such as repeaters, cables, hubs, NIC's, and connectors.

## Cables

### Coaxial
A single copper conductor with a braided metal shield and a plastic insulation layer. Resistant to signal obstruction and can carry a signal further between network devices than a twisted pair (Ethernet) cable. Coaxial cables come in thin and thick types.

### Twisted Pair
Twisted pair cables can be either shielded or unshielded. The primary difference is that a shielded twisted pair cable is guarded against electromagnetic interference. The cables are twisted together to reduce noise and crosstalk. These cables consist of 4 pairs of 2 twisted cables and can be configured for different use cases.

### Telephone Cable
A telephone cable is generally unsuitable for data intensive transfers as this cable was designed with voice communication in mind, hence it has very low bandwidth. These cables do not require twisting and are not primarily concerned with signal loss.

## Ethernet Cable
Ethernet cables today consist of 4 pairs of 2 twisted copper wire pairs. The T-568A and T-568B standards are used to determine the pinout of a cable depending on the configuration the cable is using (Straight-Through or Crossover). Crossover cables are used when two ethernet devices need to communicate directly and do not require a "middle man". As you will see from the pinout, if you were to use a straight-through wiring configuration, the devices would be trying to talk on the same line as well as listen on the same line. With a crossover, one end is transmitting on a line while the other is receiving on that line.

**T568B Standard**

When looking at a network port face on, we will number the pins from left to right as 0 - 7.

[[https://github.com/jjschweigertspersonalcollaborators/NetworkStack/tree/master/wiki/media/rj45-connector-explained.png|alt=EthernetPortPerspective]]