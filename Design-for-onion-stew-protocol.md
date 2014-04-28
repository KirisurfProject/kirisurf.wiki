Kirisurf uses a unique "onion stew" circuit organization method. In this system, each *stew* represents an abstract multiplexer that multiplexes many TCP connections. Underlying each stew are multiple *subcircuits* over which the stew's data stream is demultiplexed.

## Stew initialization and termination

Stews are started by the client opening a new subcircuit and sending 32 bytes of cryptographically random data, which acts as the stew identifier.

Attaching to the stew is done the same as initializing a stew.

Stews die when all of their constituent subcircuits die.

## Subcircuit layer

The subcircuit layer provides a reliable transport layer preserving message boundaries and order, over a changing pool of subcircuits.

### Message format

The message format is as follows:

    8 bytes sequence number (big endian)
    2 bytes payload length (big endian)
    payload

### Message reordering

A hashtable can be used to implement message reordering. For each incoming message, place in hashtable mapping sequence number to payload. After receiving each message, try to flush the hashtable.

This is vulnerable to a DoS attack in which the attacker repeatedly sends messages with extremely large sequence numbers, exhausting memory. Thus, if the hashtable gets too large the stew should be destroyed.

### Termination of a subcircuit

Termination of a subcircuit is done by sending a message with a sequence number of `0xFFFFFFFFFFFFFFFF` (the close message). After the client sends this, it should prevent any messages from higher layers from being sent via that subcircuit, but incoming messages on the subcircuit should still be processed until the server replies with another close message. Thus:

    ...                    ...
    Client sends data      ...
    Client sends close     Server sends data
                           Server sends close
    Subcircuit terminated

