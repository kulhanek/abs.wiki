## User commands ##
All commands that are prefixed with the _p_ character form a stable user interface to ABS:

| Command | Description |
| --- | --- |
| job management ||
| [psubmit](psubmit) | submit job into batch system |
| [pinfo](pinfo) | show job status |
| [pgo](pgo) | go into job working or input directory | 
| [pkill](pkill) | kill job |
| [pstatus](pstatus) | show short job status |
| [presubmit](presubmit) | resubmit job into batch system |
| [infinity-env](infinity-env) | shell for job scripts |
| job data management ||
| [psync](psync) | synchronize job data between job working and input directories |
| [parchive](parchive) | manage job archive data |
| job collections ||
| [pcollection](pcollection) | manage job collections |
| batch system ||
| [pjobs](pjobs) | show jobs owned by user |
| [pqstat](pqstat) | show all jobs |
| [pnodes](pnodes) | show computational nodes |
| [pkillall](pkillall) | kill jobs by search criteria |
| [pqueues](pqueues) | show batch queues |

## Internal commands ##
Internal commands should not be used directly by users as they can be removed from ABS or their syntax can be changed without a prior notice.    