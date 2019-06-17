the ``listen`` command of hadock is mainly made to run as a daemon and the only way to make it works is via a configuration file (see [toml](https://github.com/toml-lang/toml))

this page describes the different options and tables that can be configured for the ``listen`` command.

This page describes the options available for the version 0.6.0 of Hadock.

# general settings

general settings are configured via the default table of the configuration file.

### address
the address option defined the host:port pair where Hadock will listen for incoming packets.
valid values are:

```toml
address = "localhost:10015"
address = "0.0.0.0:10015"
address = ":10015"
```

### mode
the mode option define how Hadock will expect receiving incoming packets. Possible values
are:

* binary
* rfc1952, gzip
* binary+gzip (legacy - code branch is now disabled)

### instances
the instances option gives a list of operational instances (decoded from the Hadock headers)
for which Hadock will process incoming packets.

Packets from an operational instances not configured will be discarded by Hadock.

Possible values are:

* 0 (test)
* 1 (sim1)
* 2 (sim2)
* 255 (ops)

```toml
instances = [0, 1, 2, 255] # all operational instances
instances = [] # all operational instances
instances = [1, 2] # only sim instances
instances = [255] # only ops instances
```

### buffer
the buffer option defines the size of an internal queue where Hadock will store incoming
packets before storing these in files.

When the queue is full, Hadock will start to discard any incoming packets while no space
left in the queue.

# storage settings

storage settings define how Hadock will store on the filesystem incoming VMU packets.
One instance of Hadock can have multiple storage defined.

### location

### type
the type option defines the storage strategy used by Hadock to store VMU packets into files.

Possible values are:

* file: VMU packets will be stored in individual files
* tar: VMU packets will be stored in tar archives (only raw format)
* hrdp: VMU packets will be stored in the same way as the HRDP archive (only raw format)

### format
the format options defined how VMU data will be stored in files. The possible values of the
format option depend of the value given to the type option.

#### type = file

values are:

* raw: encode the payload of the packet directly into a file
* <empty>: transform the payload of the packet into a higher version (eg RGB image will be transform
  into png image)

#### type = hrdp

values are:

* hrdp: encode VMU packets the same way as the HRDP archive
* hadock: encode VMU packets will hadock specific metadata taken from the VMU headers

### keep-bad
the keep-bad option instructs Hadock to keep or remove bad files when a newer and a valid
version of a VMU packets is received.

This option is only effective when the *type* option is set to **file**.

Note that bad files can only be removed by Hadock when a VMU packet will be stored in the
same location whatever the time it is received. In other words, if the same packets is
reveiced two or more time and its final location is always the same, any bad version of
this packet will be removed by Hadock.

### interval
the interval option defines an interval of time before performing an automatic rotation of a file.

This option is only taken into account when the type option is set to *tar* or *hrdp*

### timeout
the timeout option defines an interval of time to wait without having received any packets before performing an automatic rotation of a file.

This option is only taken into account when the type option is set to *tar* or *hrdp*

### maxcount
the maxcount option defines the maximum number of packets written in a file before triggering a automatic rotation

This option is only taken into account when the type option is set to *tar* or *hrdp*

### maxsize
the maxsize option defines the maximum number of bytes written in a file before triggering a automatic rotation

This option is only taken into account when the type option is set to *tar* or *hrdp*

### levels
this option allows to configure how the directory structure will be created by Hadock on the
filesystem or in tar archive.

Possible values are:

* classic: instance+type+mode+source
* upi
* source
* instance: OPS, SIM1, SIM2, TEST
* type: images, sciences
* mode: realtime, playback
* year
* doy
* hour
* minute
* vmu
* acq

examples:

```toml
levels = ["classic", "vmu"]
levels = ["upi", "source", "acq"]
```

### time
this option define the time that Hadock should used to create directory when it has to create
the timestamped part of the directory structure (when configured)

```toml
time = "acq"
levels = ["upi", "source", "year", "doy", "hour", "min"]
```

### control

#### type


### share

these settings are defined as child section of a storage section. A storage section can have only
one share section. Moreover, share options are only taken into account when the value of the type option is set to file

#### location

#### link

Possible values are:

* hard: create a hard link
* soft: create a soft link
* <empty>: create a hard link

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
