## Introduction

This document describes the multiplexing system used throughout Kirisurf. Essentially, the protocol here is capable of multiplexing up to 65536 streams onto one stream.

## Wire format

There are five types of messages: `OPEN`, `CLOSE`, `DATA` `MORE`, and `IGNORE`. They have codes `0x10`, `0x11`, `0x12`, `0x13`, and `0x00` respectively.

The format of a message, on the wire, is as follows:

    2 bytes: body length, little endian
    1 byte:  message type
    2 bytes: stream id
    varlen:  body

The length of a message, of course, is limited to 65535 bytes, but a limit of 8192 bytes is used in practice to mitigate head-of-line blocking.

The stream id is used to identify messages belonging to different streams.

## Opening a stream

The initiator sends a message of type `OPEN`. The stream id should be set to the desired identifier of the new stream.

The two sides immediately start keeping track of this stream and sending/receiving data. There is no reply to the `OPEN` message; fatal errors are assumed to result in an immediate close of the resulting socket rather than any error. 

## Closing a stream

The initiator of the close sends a message of type `CLOSE`, with the stream id of the stream to be closed. Both sides then forget about the stream and stop sending any data related to the stream.

## Sending data over a stream

The sender simply sends over the data with messages of type `DATA`, with stream id being correctly set, subject to the constraints of the flow control system detailed below.

## Flow control

We don't want a slow reader of one encapsulated socket slowing down other sockets. Thus, we use a simple stop-and-wait acknowledgement system. Each end must send a message of type `MORE`, for each stream id, for each 512 `DATA` messages received on that stream id. Each end must also refrain from sending more than 512 unacknowledged messages.

## Junk messages

`JUNK` messages are used for obfuscation or keepalives.

## Applications in Kirisurf

This multiplexing system is used on top of the raw scrambling system in BLABLABLA to form the main obfuscation transport between Kirisurf nodes. In that case, `JUNK` messages are used for obfuscation, and the protocol running on top of the encapsulated streams is KiSS. 

In addition, this protocol is also used end-to-end running on an established circuit. In that case, the protocol running on the encapsulated streams is SOCKS 5.