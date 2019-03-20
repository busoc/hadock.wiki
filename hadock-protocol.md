hadock expects receiving HRDL packets from its clients embedded in its own custom protocol. This protocol has been designed in order for hadock to:

1. identift the version of the hadock protocol used by its client
2. identify the version of the VMU protocol that carry the HRDL packets
3. identify the instance (simulation, real-time, test) of the HRDL packets
4. being able to get the status of the connection with its client.

hadock proposes two versions of its protocol and an alternative that used gzip for the "transport" of HRDL packets:

1. unfragmented
2. fragmented
3. gzip: this method will be deprecated soon and no longer supported

the main difference between the fragmented and unfragmented version of the hadock protocol is to let the choice to the clients to choose if they prefer send a HRDL packet in multiple chunk or fully.

the main fields (in the correct order):

* synchronization word (0xf82e3553), 32bits
* hadock protocol version, 4bits
* VMU protocol version, 4bits
* instance (ops, sim1, sim2, test), 8bits
* fragment (only fragmented), 16bits
* counter (only fragmented), 16 bits
* sequence counter, 16bits
* length, 32 bits
* HRDL packet
* checksum (see [rfc1071](https://tools.ietf.org/html/rfc1071))

