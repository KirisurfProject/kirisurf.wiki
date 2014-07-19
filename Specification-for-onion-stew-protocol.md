**NOTE!!! This protocol is currently not in use, and is experimental. A preliminary implementation is in the ll/onionstew folder!**


***


Kirisurf uses a unique "onion stew" circuit organization method. In this system, each *stew* represents an abstract multiplexer that multiplexes many TCP connections. Underlying each stew are multiple *subcircuits* over which the stew's data stream is demultiplexed.

## Stew initialization and termination

Stews are started by the client opening a new subcircuit and sending 32 bytes of cryptographically random data, which acts as the stew identifier. **The first byte must be 0x00**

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

## Stew layer

The stew layer uses the interface presented by the subcircuit layer. It is a really simple connection multiplexing system.

### Message format

Messages are in the following format:

    1 byte: message type
    2 bytes: socket ID
    variable length: payload

Message types are:

    M_OPEN  = 0x00
    M_CLOSE = 0x01
    M_DATA  = 0x02
    M_MORE  = 0x03
    M_DNS   = 0x10

### Opening a connection

To open a connection, the client sends a message of type `M_OPEN`, with socket ID being the desired socket ID, and the payload being the desired destination in `host:port` form.

### Closing a connection

Closing a connection uses the `M_CLOSE` message type with the appropriate socket ID.

### Sending data

Send data using the `M_DATA` message type.

### Flow control

Every 256 messages received, `M_SEND` should be sent. This is a simple stop-and-wait flow control system to prevent one slow reader from blocking everybody else. Things such as ACKs are obviously all handled by TCP.