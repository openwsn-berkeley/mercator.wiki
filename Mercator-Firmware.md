This page details the Mercator firmware running on the motes.

## Overview

TODO

## Packet Format

Each transmitted packet has the following format:

```
<sourcemac> <counter> <fillbyte> <fillbyte> <fillbyte> ... <fillbyte>
    8B         2B         1B         1B         1B             1B

<-------------------------- length bytes --------------------------->
```

## Serial Interaction

TODO

## Building the Firmware

TODO