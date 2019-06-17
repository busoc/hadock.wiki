the ``listen`` command of hadock is mainly made to run as a daemon and the only way to make it works is via a configuration file (see [toml](https://github.com/toml-lang/toml))

this page describes the different options and tables that can be configured for the ``listen`` command.

# general settings

# storage settings

# processed parameters settings

# proxy settings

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
