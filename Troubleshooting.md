The following outlines possible fixes to errors.

***

### Command-line errors
Errors that may occur in the command-line.
| Error | Solution |
| --- | --- |
|-bash: python: command not found | Try module load conda or ml conda.|

***

### Sbatch errors
Errors that occur when trying to run a job.
| Error | Solution |
| --- | --- |
|sbatch: error: Batch job submission failed: Invalid qos specification| Check to make sure there is a valid allocation id.|
|sbatch: error: Batch job submission failed: Invalid account or account/partition combination specified | Check to make sure there is a valid allocation id.|

***

### Job errors
Errors that occur during setup or after running a job that may be seen in the error logs.
| Error | Solution |
| --- | --- |
| [0] Unable to get the allocation id or email with the username {}.| Make sure you typed in your ACCESS id correctly and re-enter it or manually type in your allocation or email.
| [1A] File provided doesn't exist or the path is incorrect:|Check to make sure files have been placed in the correct folder and that your workflow label is correct|
| [1B] Error: cannot find file: |Check to make sure files have been placed in the correct folder and that your workflow label is correct|
| [1 - 6] slurmstepd: error: *** JOB ##### ON #### CANCELLED AT 2025-07-30T11:23:54 DUE TO TIME LIMIT *| In the header of the script, increase the amount of time|
|[1 - 6] slurmstepd: error: Detected 1 oom_kill event in StepId=#######.batch. Some of the step tasks have been OOM Killed| In the header of the script, change the amount of memory or use a wholenode partition instead of shared.|
