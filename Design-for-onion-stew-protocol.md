Kirisurf uses a unique "onion stew" circuit organization method. In this system, each *stew* represents an abstract multiplexer that multiplexes many TCP connections. Underlying each stew are multiple *subcircuits* over which the stew's data stream is demultiplexed.

## Stew initialization and termination

Stews are started by the client opening a new subcircuit and sending 32 bytes of cryptographically random data, which acts as the stew identifier.

Attaching to the stew is done the same as initializing a stew.

Stews die when all of their constituent subcircuits die.

## Stew layer

The stew layer provides a reliable transport layer preserving message boundaries and order, over a changing pool of subcircuits.

### Message format

Nothing 