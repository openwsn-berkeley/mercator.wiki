This page details the Mercator firmware running on the motes.

## Overview

TODO

## Getting the Firmware

TODO

## Serial Protocol

This page details the serial protocol used for driving the motes.

#### Overview

TODO

#### HDLC encoding

TODO

#### Serial Frame Format

TODO

## Wireless Protocol

#### Overview

TODO

#### Wireless Packet Format

Each transmitted packet has the following format:

```
<sourcemac> <counter> <fillbyte> <fillbyte> <fillbyte> ... <fillbyte>
    8B         2B         1B         1B         1B             1B

<-------------------------- length bytes --------------------------->
```
