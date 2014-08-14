# Introduction

Kirishare attempts to create a bandwidth-friendly interface for sharing files. This is to alleviate the problem of people attempting to crowd the TCP-proxying part of Kirisurf with file-sharing traffic, such as large HTTP downloads or BitTorrent, as often happens with Tor. In addition, the Internet lacks a reliable, permanentish, anonymous file store; BitTorrent is strictly speaking a sharing service and it fails without "seeds".

While it would be technically possible to run public anonymous BitTorrent seeding boxes, such a service would open gigantic security and legal problems. Kirishare cryptographically shifts liability to users; it would also allow legal private backuping of copyrighted works, which is usually impossible/illegal with ordinary cloud services.

Kirishare provides a simpler, although less versatile, model of anonymous publishing than Tor's hidden services. Hidden services have the problem that the publisher needs to stay online, and that the publisher ultimately sends the traffic that gets to the consumer; attacks can use traffic analysis combined with this fact to pinpoint the location of the publisher. Kirishare instead distributes static information across the network.

Finally, Kirishare provides non-repudiation of uploaded files. Uploaded files can never be deleted, even by the owner, and their integrity is cryptographically ensured. The network also produces a consensus on *when* the file appeared on the network, making a reasonably sound witness of the creation date of the file. This can provide very useful functions, such as proof of knowledge before a certain date.

# Distributed hash table

Kirishare is based fundamentally on a distributed hash table. The keys of the hashtable are 64 bits long, and represent points on a circle. There are `2^64` evenly spaced points on the circle, and counted clockwise from the top. The distance is counted clockwise.

The value of each table entry is a blob of up to 4 megabytes long.

## DHT protocol

### Connection inititiation

Connection initiation is by building a Kirisurf circuit to the node and using subchannel 240.

### Protocol messages

The Kirishare DHT protocol, henceforth KiriDHT protocol, is a stateful request-response protocol.

Requests are formed by concatenating a four-byte request identifier with a request body; responses are structured similarly.

### Creating a key-value pair

A request with identifier `NKEY` is sent to an arbitrary node. The body is 12 bytes long and is the desired key, and then the 32-bit length of the value.

The node replies with response `OKAY` with no body.

The uploader then streams across the contents of the value, with identifier `OKAY`.

The node, after receiving all this, replies `OKAY` again.

### Retrieving a value by key

A request with identifier `RETR` is sent to an arbitrary node. The body is 12 bytes long and is the desired key.

The node replies with response `OKAY`, the 32-bit length of the value, then the whole value.

### Routing

Since this is a DHT, we can't have the client decide where the value ends up. Neither do we want to allow nodes to know their predecessors. Thus, whenever we know the next hop, we repeat previous messages and forward subsequent messages to the next hop. This way, the next hop still thinks a new client is incoming.

If we know we are the final hop, then we do the processing.

# File representation format

## Shard format

Files are divided into shards. Each shard contains a maximum of 4 MiB. 