mempercpu is a [resource](Resources) specification for the [psubmit](psubmit) command.

### Syntax ###
```bash
mempercpu=VALUE[unit]
```

### Description ###
It specifies value of the [mem](mem) resources as VALUE * [ncpus](ncpus). _unit_ can be _k_ (kB), _m_ (MB), _g_ (GB), and _t_ (TB). The default unit is _k_. If [mem](mem) is explicitly specified then setup calculated from [mempercpu](mempercpu) is ignored.