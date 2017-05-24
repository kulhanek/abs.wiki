## User commands ##
All commands that are prefixed with the _p_ character, [inifinity-env](infinity-env), and [abs-config](abs-config) form a stable user interface:

| Command | Description |
| --- | --- |
| [abs-config](abs-config) | menu driven configuration of ABS |
| [infinity-env](infinity-env) | shell for job scripts |
| [paliases](paliases) | management of resource alliases |
| [parchive](parchive) | manage job archive data |
| [pcollection](pcollection) | manage job collections |
| [pgo](pgo) | go into job working or input directory | 
| [pinfo](pinfo) | show job status |
| [pjobs](pjobs) | show jobs owned by user |
| [pkill](pkill) | kill job |
| [pkillall](pkillall) | kill jobs by search criteria |
| [pnodes](pnodes) | show computational nodes |
| [presubmit](presubmit) | resubmit job into batch system |
| [pqstat](pqstat) | show all jobs |
| [pqueues](pqueues) | show batch queues |
| [psanitize](psanitize) | fix job input data according to requested computational resources |
| [pstatus](pstatus) | show short job status |
| [psubmit](psubmit) | submit job into batch system |
| [psync](psync) | synchronize job data between job working and input directories |


## Internal commands ##
Internal commands should not be used directly by users as they can be removed from ABS or their syntax can be changed without a prior notice.

| Command | Description |
| --- | --- |
| abs-get-setup-item | get setup item either from user or system configuration |
| abs-get-work-dir | get working directory |
| abs-ijobs | management of ijobs |
| abs-restore-env | restore job environment variables |
| abs-update-infofile | update info file |