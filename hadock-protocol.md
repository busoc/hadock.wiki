hadock expects receiving HRDL packets from its clients embedded in its own custom protocol. This protocol has been designed in order for hadock to:

1. identift the version of the hadock protocol used by its client(s)
2. identify the version of the VMU protocol that carry the HRDL packets
3. identify the instance (simulation, real-time, test) of the HRDL packets
4. being able to get the status of the connection with its client.

hadock proposes two versions of its protocol and an alternative that used gzip for the "transport" of HRDL packets:

1. unfragmented
2. fragmented
3. [gzip](https://tools.ietf.org/html/rfc1952)

note that the gzip method will soon be deprecated and support for it removed in later release
of hadock.

the main difference between the fragmented and unfragmented version of the protocol is to let the choice to the clients to choose if they prefer to send a HRDL packet in multiple chunks or not.

the protocol defines the following fields (in the correct order):

* synchronization word (0xf82e3553)
* hadock protocol version
* VMU protocol version
* instance (ops, sim1, sim2, test)
* fragment (only fragmented)
* counter (only fragmented)
* sequence counter
* length
* HRDL packet
* [packet checksum](https://tools.ietf.org/html/rfc1071)

note that each field shall be encoded in networkd byte order (big endian).
