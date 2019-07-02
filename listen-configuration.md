the ``listen`` command of hadock is mainly made to run as a daemon and the only way to make it works is via a configuration file (see [toml](https://github.com/toml-lang/toml))

this page describes the different options and tables that can be configured for the ``listen`` command.

This page describes the options available for the version 0.6.0 of Hadock (not yet release at the time of writing).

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
base directory where Hadock will create sub-directories and store files/data.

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

#### type = tar, type == hrdp
the interval option defines an interval of time before performing an automatic rotation of a file.

#### type = file
when the storage type is set to file, the interval option is used to define the granularity of the minute folder (see levels option),

```toml
interval = 300 # minute directory (if configured via levels option) will only contains 5 minutes of data
```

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
# VMU time: year=2019, doy=195, hour=10, minute=7
# ACQ time: year=2019, doy=105, hour=18, minute=43
# UPI: HadockRules
# Instance: Test
# Mode: Playback
# Source: 99
# Type: sciences
levels = ["classic", "vmu"] # TEST/sciences/playback/99/2019/195/10/05/<filename>
levels = ["upi", "source", "acq"] # HadockRules/99/2019/105/18/40/<filename>
```

### time
this option define the time that Hadock should used to create directory when it has to create
the timestamped part of the directory structure (when configured)

```toml
# VMU time: year=2019, doy=195, hour=10, minute=7
# ACQ time: year=2019, doy=105, hour=18, minute=43
# UPI: HadockRules
# Instance: Test
# Mode: Playback
# Source: 99
# Type: sciences
time = "acq"
levels = ["upi", "source", "year", "doy", "hour", "min"] # HadockRules/99/2019/105/18/40/<filename>
```

### control
the control table allows to define for which VMU packets the storage strategy will be applied.

```toml
# note the trailing comma
control = {
  type = "channel",
  allow = [],
  reject = ["lrsd"],
}
```

#### type
the type option defined on which field the filter will be apply.

Possible values are:

* channel: Hadock will check the source channel of a VMU packet
* source: Hadock will check the source/origin of a VMU packet

#### allow
allow defined a list of channel or source (depending of the type option - see above) that are accepted by the filter and then VMU packets originating from the given channels/sources will be
stored by the current storage

#### reject
reject is the opposite of allow.

### share

these settings are defined as children section of a storage section. A storage section can have only
multiple share section. Moreover, share options are only taken into account when the value of the type option is set to file

**most of the option of the storage section can also be used in the share sub section**

#### location
base directory where links will be created. Note that share section can also have the following options (with the same meaning as describe above) with their specific values

* time
* interval
* levels

#### link
the link option defines the type of link that Hadock should create from a source to a destination file

Possible values are:

* soft
* hard (or empty)

# processed parameters settings

### interval
interval of time to wait before sending/creating a new processed parameters at the location of a notifier.

### age
time elapsed in seconds after which a VMU packet is not taking into account when creating a processed parameters

### notifiers

#### type
the type of notifier

Possible values are:

* logger: print processed parameters on stderr/stdout
* udp: send processed parameters in the given location (any valid UDP address - host:port)
* /dev/null: print processed parameters in a fake file

#### location
the location where processed parameters will be written (only usefull when type is set to udp)

#### source (should be named mode)
only accept VMU packets from the given mode.

Possible values are:

* <empty>: packets from realtime and playback
* playback: only packets from playback are taken into account for this notifier
* realtime: only packets from realtime are taken into account for this notifier

#### instance
only accept VMU packets from the given instance.

Possible values are:

* -1: all instance
* 0: only TEST
* 1: only SIM1
* 2: only SIM2
* 255: only OPS

#### channels
only accept VMU packets from the given list of channels

Possible values are:

* empty list: all channels
* 1: only vic1
* 2: only vic2
* 3: only lrsd

# proxy settings

settings for cascading packets from one instance of hadock to another instance.

### address
listening address of a remote instance of Hadock

### size
number of connections to open to a remote instance of Hadock

Note: one instance of hadock can only cascade to one and only one remote instance
of hadock.

# module settings

Hadock can load external plugin (with a specific interface)

### location
location where the Hadock plugin can be found

### config
list of optional configuration files (depends of the plugin) that should be given to the plugin after
having loaded it.

Note that if multiple configuration files are given, Hadock will initialize one instance of the plugin per configuration file.

the interface (API) of the plugin should be one of the following:

```go
func New() (hadock.Module, error) {}
// or
func New(string) (hadock.Module, error) {}

```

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

  [[storage.share]]
  location = "var/hadock/share/upi"
  link     = "hard"
  levels   = ["upi", "source", "acq"]
  interval = 60

  [[storage.share]]
  location = "var/hadock/share/classic"
  link     = "hard"
  levels   = ["classic", "acq"]
  interval = 60

[pool]
interval = 1

[[pool.notifiers]]
type     = "udp"
instance = -1
location = "239.192.0.1:33001"
channels = []
source   = ""
```
