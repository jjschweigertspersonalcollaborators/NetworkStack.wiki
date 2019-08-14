# Data Link Layer

## Background


## Protocol
* Point to Point Protocol (PPP)
* High Level Data Link Control (HDLC)

## Data
Frame

## Structure

### PPP
| Index | Name | Size (byte) |
| ------------- | ----------------- | ----------------- |
| 0 | Flag | 1 |
| 1 | Address | 1 |
| 2 | Control | 1 |
| 3 | Protocol | 1-2 |
| 4 | Payload | Var |
| 5 | FCS | 2-4 |
| 6 | Flag | 1 |

<br>

**Packet Sizes Without Payload (byte)**

Minimum: 7

Maximum: 10

### HDLC