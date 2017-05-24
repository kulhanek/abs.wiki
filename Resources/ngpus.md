ngpus is a [resource](Resources) specification for the [psubmit](psubmit) command.

### Syntax ###
```bash
ngpus=NUMBER
```

### Description ###
NUMBER is total amount of requested GPUs. The dafult value is 0. Note that GPUs cannot be requested without CPU cores.