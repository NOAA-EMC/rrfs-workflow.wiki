## 1.Background

It is known that currently the `rocoto` workflow does not work well with scrontab on Gaea.    
We get the following errors quite often:
```
.... the server process at druby://gaea61.ncrc.gov:36461 died
....Submission....probably, but not necessarily, failed.  It will be resubmitted
```

The root cause is that `rocotorun` spawns daemon `bqserver` (BatchQueueServer) processes to perform the actual job submissions. Some of these daemons may not be able to finish before rocotorun exits. They therefore remain alive until the next rocotorun invocation harvests the results of the previous pending submissions. This behaves correctly when executing rotocorun from an interactive shell or through `crontab`. 

`scrontab`, however, is a totally different story. All processes (whether daemon or not) spawned within a scrontab job are killed once the job exits. As a result, the next rocotorun invocation can never harvest the results of the previous pending submissions. This is why we encounter the errors described above when running rocotorun through scrontab.

## 2. Solution (works but not as smoothly as crontab)
Our solution is to execute two `rocotorun` commands in a single scrontab job. The first one does normal job submissions, while the second one only harvest the results of previous pending submissions.     

To give bqservers some buffer time to complete all target submissions, we wait a few seconds between two `rocotorun` invocations. This becomes especially important when a single rocotorun invocation may submit hundreds of jobs, such as for ensemble workflows.

In `rrfs-worklow (mpas-jedi)`, the default waiting time is set to 60s in `run_rocoto.sh`. Users may adjust this value for unusual or extreme situations. However, 60 seconds should be acceptable for most use cases, considering that `run_rocoto.sh` is typically executed at intervals of 5 minutes or longer.

## 3. Implications
It appears that a `rocotorun` process launched through `scrontab` cannot access `bqserver` processes launched from an interactive shell, and vice versa. Therefore, it is recommended to use either `scrontab` or an interactive shell to manage a workflow, but **NOT both** if possible. Mixing the two may cause the issue described in Section 1 to appear unexpectedly.

If `rrun`, `rboot`, `rwind`, or similar commands have already been executed from an interactive shell while a `scrontab` job for the same experiment is running , `rharvest` can be run at the command line a few seconds later to ensure that all pending submissions have been harvested so that the next scrontab rocotorun does not resumbit already-successfully-submitted jobs.

## 4. Petition for crontab
Although we have found a workaround for the orchestration issue between `Rocoto` and `scrontab`, the workflow is still not as seamless as it would be with crontab and it is very easy to break this orchestration.    

It therefore still is worthwhile to petition for `crontab` support on Gaea. Hopefully, the system administrators can provide some form of `crontab` access in the future, even if it comes with strict limitations.







