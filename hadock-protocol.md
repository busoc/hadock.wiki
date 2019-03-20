hadock expects receiving HRDL packets from its clients embedded in its own custom protocol. This protocol has been designed in order for hadock to:

1. identify the version of the VMU protocol that carry the HRDL packets
2. identify the instance (simulation, real-time, test) of the HRDL packets
3. being able to get the status of the connection with its client.

hadock proposes two versions of its protocol and an alternative that used gzip for the "transport" of HRDL packets:

1. unfragmented
2. fragmented
3. gzip

