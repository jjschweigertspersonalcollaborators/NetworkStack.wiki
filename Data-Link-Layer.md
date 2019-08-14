# Data Link Layer

## Background


## Protocol
Ethernet

## Data Encapsulation
Frame

## Structure

| Index | Name | Size (byte) |
| ----- | ---- | ----------- |
| 0 | Preamble | 7 |
| 0 | Start Frame Delimeter | 1 | 
| 1 | Destination MAC Address | 6 |
| 2 | Source MAC Address | 6 |
| 3 | Tag | 4 |
| 4 | Ether-Type | 2 |
| 5 | Payload | 0-1500 |
| 6 | FCS | 4 |

<br>

**Frame Sizes (byte)**

Minimum: 30

Maximum: 1530

<br>

## Frame Parts

### Preamble

<br>

**Buffer/Clock Bits** 

The first 7 bytes of the preamble are used as a buffer or to sync clocks between links for data velocity.

<br>

**SFD** 

The last byte signals where the preamble ends and where the proceeding Ethernet frame begins.

<br>

### Destination MAC Address

The device MAC address of the where the frame is headed to.

<br>

### Source MAC Address

The device MAC address where the frame is coming from.

<br>

### Tag


### Ether-Type


### Payload


### FCS
