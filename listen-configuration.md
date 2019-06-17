the ``listen`` command of hadock is mainly made to run as a daemon and the only way to make it works is via a configuration file (see [toml](https://github.com/toml-lang/toml))

this page describes the different options and tables that can be configured for the ``listen`` command.

# general settings

general settings are configured via the default table of the configuration file.
The options are:

* address: listening address of Hadock <host:port>
* mode:    how Hadock is expecting receiving packets
* instances: list of operational instances for which a specific instance of Hadock
will process the incoming packets
* buffer: size of an internal queue of VMU packets. When the queue is full, Hadock
will begin to discard new incoming packets until space is again available in the queue

# storage settings

storage settings define how Hadock will store on the filesystem incoming VMU packets.
One instance of Hadock can have multiple storage defined.
The options are:

* type: storage type to used (file, tar, hrdp)
* format: depending of the type used the values can be:
  * file: raw or empty
  * tar: empty
  * hrdp: hrdp or hadock
* location: base directory where the tree structure will be created and files stored
* keep-bad: (only for file storage) remove bad files from directory when a newer version
of a file has been received

some options allow to perform automatic rotation when the file type is configured to
hrdp or tar

* interval: perform a rotation automatically every interval seconds
* timeout: perform a rotation automatically after timeout seconds (time without having received any packets)
* maxcount: maximum number of packets written in a file to trigger an automatic rotation
* maxize: maxium size of bytes written in a file to trigger an automatic rotation

some options allow to customize the tree structure created by hadock:

* time: use the VMU time or the ACQ time to create the time part of the directory structure
* levels: define how the directories and the files are organized on the filesystem
* interval: granularity

some options allow also to create links between part of the archive. Most of the options to the
share sub table are identical to the storage table. but only two are really relevant:

* location:
* link: type of link created from the source directory to the destination directory.

# processed parameters settings

# proxy settings

settings for cascading packets from one instance of hadock to another instance.
The options are:

* address: listening address of a remote instance of hadock
* size: number of connections to open to a remote instance of hadock

Note: one instance of hadock can only cascade to one and only one remote instance
of hadock.

# sample configuration file

```
address     = "localhost:10015"
mode        = "binary"
instances   = [0, 1, 2, 255]
buffer      = 1024

[proxy]
address = "localhost:10016"
size    = 8

[[storage]]
type     = "file" # file || tar
format   = "raw"
location = "var/hadock/data/l0"
control = {
 type   = "channel",
 accept = [], # accept sources, if empty allow all
 reject = ["lrsd"], # reject sources, if empty allow all
}
time    = "vmu"
levels   = ["classic", "vmu"]
interval = 300

  [storage.share]
  location = "var/hadock/share/l0"
  link = "hard"

[pool]
interval = 1

[[pool.notifiers]]
type     = "udp"
instance = -1
location = "239.192.0.1:33001"
channels = []
source   = ""
```
