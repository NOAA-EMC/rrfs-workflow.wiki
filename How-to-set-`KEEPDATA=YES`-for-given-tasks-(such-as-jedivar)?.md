Generally, we are expected to set `KEEPDATA=NO` when running rrfsv2 experiments so as to purge temporary `DATA` and `UMBRELLA_DATA` in time to save lots of disk space.

But one may want to keep `DATA` (or `UMBRELLA_DATA`) for a specific task in the debugging process. For example, we may want to keep all JEDIVAR task run directories for further examination.

We can do this by modifying the `rrfs.xml` file.
1. locate the JEDIVAR task in `rrfs.xml`:
```
<task name="jedivar" cycledefs="prod" maxtries="1">
  <command>&HOMErrfs;/workflow/sideload/launch.sh JRRFS_JEDIVAR &HOMErrfs;</command>
  <join><cyclestr>&LOGROOT;/rrfs.@Y@m@d/@H/det/rrfs_jedivar_d12km_@Y@m@d@H.log</cyclestr></join>

  <jobname><cyclestr>d12km_jedivar_c@H</cyclestr></jobname>
  <account>rtrr</account>
  <queue>batch</queue>
  <partition>u1-compute</partition>
  <walltime>00:30:00</walltime>
  <nodes>4:ppn=20</nodes>
  <native>--exclusive</native>
  &task_common_vars;
  <envar><name>EXTRN_MDL_SOURCE</name><value>GFS</value></envar>
  <envar><name>PHYSICS_SUITE</name><value>convection_permitting</value></envar>
  <envar><name>REFERENCE_TIME</name><value>@Y-@m-@dT@H:00:00Z</value></envar>
  <envar><name>YAML_GEN_METHOD</name><value>1</value></envar>
  <envar><name>COLDSTART_CYCS_DO_DA</name><value>false</value></envar>
  <envar><name>DO_RADAR_REF</name><value>false</value></envar>
  <envar><name>HYB_WGT_ENS</name><value>0.0</value></envar>
  <envar><name>HYB_WGT_STATIC</name><value>1.0</value></envar>
  <envar><name>HYB_ENS_TYPE</name><value>1</value></envar>
  <envar><name>HYB_ENS_PATH</name><value></value></envar>
  <envar><name>ENS_BEC_LOOK_BACK_HRS</name><value>1</value></envar>

  <dependency>
......
```
2. Add an additional  `<envar>` line before `<dependency>`
```
  <envar><name>KEEPDATA</name><value>YES</value></envar>
```
This additional `<envar>` will ovewrite the default `KEEPDATA=NO` setting.

Now one is able to run RRFSv2 experiments with `DATA` and `UMBRELLA_DATA` purged in time except the JEDIVAR task