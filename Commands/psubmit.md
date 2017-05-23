Submit a job into a batch system. This command is member of [user commands](Commands#user-commands).

### Syntax ###
```bash
psubmit [OPTIONS] [--] <queue/alias> <jobscript/jobinput> [resource1 [resource2 ...]]
```  

### Description ###
Submit a job, which is specified either as a __jobscript__ or __jobinput__ for [autodetected jobs](Auto-Detected-Jobs), into a batch server. The batch server is determined from a __queue__ or __alias__. Requested resources are read from the alias if specified or from arguments after the job script or input specification.

### Arguments ###
| queue | |
| alias | |
| jobscript | |
| jobinput | |
| resource | |


### Options ###
| -n, --numofcopies NUM | it lunches the job by NUM times (Default: 0) |
| -i, --ignore | ignore run-time files |
| -y, --yes | assume yes in the confirmation of the job submission |
| -s, --silent | decrease verbosity to minimum |
| -e, --expert | it disables some tests of input parameters allowing injection of unsupported resources directly to the batch server |
| -r, --repeat | repeat job submission in the case of the batch server error |
| -v, --verbose | increase output verbosity |
| --version | output version information and exit |
| -h, --help | display this help and exit |

