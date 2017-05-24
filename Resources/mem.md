mem is a [resource](Resources) specification for the [psubmit](psubmit) command.

### Syntax ###
```bash
mem=VALUE[unit]
```

### Description ###
VALUE is total requested memory for job execution. _unit_ can be _k_ (kB), _m_ (MB), _g_ (GB), and _t_ (TB). Default unit is _k_. If _mem_ is explicitly specified by a user then setup calculated from [mempercpu](mempercpu) is ignored.