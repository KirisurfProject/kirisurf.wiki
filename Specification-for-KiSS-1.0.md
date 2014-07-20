## Introduction

KiSS (Kirisurf Secure Sockets) 1.0 is a secure channel implementation. Essentially, it does what TLS does, but in a much more simple and, well, KISS (Keep It Simple, Stupid) way. This makes it very simple to implement securely.

## Key exchange

KiSS starts out by doing a key exchange. Each party has a long-term 2048-bit Diffie-Hellman key pair in Group 14 as defined in RFC 3526. During the key exchange, both parties do:

    Generate an ephemeral key pair in Group 14
    Send long-term public key
    Send ephemeral public key
    Get their long-term public key
    Get their ephemeral public key
    Generate Secret 1, by calculating DiffieHellmanSecret(theirLongTermPubkey, ourLongTermPubkey)
    Generate Secret 2, by calculating DiffieHellmanSecret(theirEphemeralPubkey, ourEphemeralPubkey)
    Generate Master Secret, by appending Secret 2 to Secret 1
    Generate write key, HMAC-SHA-512(append(MasterSecret, TheirEphPubKey), "KiSS-1.0")
    Generate read key, HMAC-SHA-512(append(MasterSecret, OurEphPubKey), "KiSS-1.0")

We then initiate 448-bit Blowfish-CTR states for writing and reading.

Note that the handshake provides both authentication and forward secrecy. The initiator, which is unauthenticated, randomly generates a new "long-term" pubkey each time, essentially making it another ephemeral key.

The reason for this expensive-looking handshake is mostly due to implementation convenience: initiator and responder have the same code. This is to reduce code duplication and prevent bugs which are fixed in one end but unseen on the other.

Blowfish is because it is generally fast in any not-horribly-slow language. It is highly secure as long as problems with the 64-bit block size don't appear. On the other hand, AES is quite slow without very good register allocation by a compiler and/or hardware acceleration.

(Salsa20/Chacha20 is probably a better choice; however KiSS was one of the first-made parts of Kirisurf, and key agility was purposefully avoided to completely eliminate the possibility of downgrade attacks. KiSS 2.0 if it ever comes will probably use Chacha20 or Chacha12) 

## Transport protocol

Everything afterwards involves sending across messages. To send `n` bytes in variable `tosend`:

    tag := SHA1-HMAC(tosend, WriteKey)
    ciphertext := BlowfishCTR(append(tag, tosend), WriteState)
    send length of ciphertext, 2 bytes, little endian
    send ciphertext

Reading is obvious.

(SHA-1 is not very secure, but it should be less vulnerable to collision attacks if used with MAC-then-Encrypt. Obviously something like BLAKE2s would be much better, but BLAKE2s seems to suffer massively from horrible compilers like the one Go uses. SHA-1 uses much less registers. Maybe I should stop crippling things to expect bad compilers...)

Closing connection simply involves slamming connection shut. I don't really think TLS's alert system is that good: sure attacker can perform truncation attacks, but OTOH it isn't practical at all to treat data as possibly invalid until the connection is closed, which may be never. If truncation causes problems that's a problem with the carried protocol.