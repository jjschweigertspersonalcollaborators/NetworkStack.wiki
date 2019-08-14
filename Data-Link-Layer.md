# Data Link Layer

## Background


## Protocol
* Point to Point Protocol (PPP)
* High Level Data Link Control (HDLC)

## Data
Frame

## Structure

| Index | Name | Size (byte) |
| ----- | ---- | ----------- |
| 0 | Preamble | 8 |
| 1 | Destination Address | 6 |
| 2 | Source Address | 6 |
| 3 | Tag | 4 |
| 4 | Ether-Type | 2 |
| 5 | Payload | 0-1500 |
| 6 | FCS | 4 |

<br>

**Frame Sizes (byte)**

Minimum: 30

Maximum: 1530