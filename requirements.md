the following list summarizes some of the requirements of hadock.

1. hadock shall listen for HRDL packets coming from operationnal (realtime, simulation, test instances) high rate data stream.
   1. It shall accept HRDL packets via TCP
   2. It may accept HRDL packets via UDP and/or UNIX sockets
2. hadock shall be able to decode HRDL headers (VMU mkI and VMU mkII)
3. hadock shall be able to store raw data of each HRDL packets received
   1. HRDL data shall not be modified
   2. Only data of HRDL packets will be stored. The HRDL packet can be discarded
   3. Metadata shall be stored near to the raw data (only for images)
   4. data coming from different instances shall be stored in different directories
   5. data of different type shall be stored in different directories
   6. data of different mode shall be stored in different directories
   7. data of different payload shall be stored in different directories
   8. the directory structure where data will be stored may be configurable
   9. data of same dataset shall not be overwritten
4. hadock shall be able to distribute data to external clients
   1. raw data
   2. converted data
5. hadock shall generate processed parameters at regular interval to summarize the status of the incoming HRDL stream
6. hadock shall be able to load plugins on demand
7. hadock shall not have any dependencies to any external tools
   
