**All configurations should be set in `config.*` files under `parm/config/`**    

### 1. exp.setup
Setting the top level of options. Users can preempt some settings here.  
NOTE: variables only needed in the workflow setup step and NOT needed in runtime will be dropped in the final copy of exp.setup under EXPDIR.

### 2. Standard variables
#### 2.1 The [NCO standards](https://www.nco.ncep.noaa.gov/idsb/implementation_standards/ImplementationStandards.v11.0.0.pdf) has defined a set of variables. We should not change the meaning and usage of these variables and should not create new variables for anything covered by the NCO standard variables.

#### 2.2 NCO variables relevant to non-NCO users:  
_We try to understand these variables from our perspective. Correct us if not right  _
    
`NET`: different domain, grid configurations of a model, such as conus12km, conus3km, atl12km, rrfs_a, rrfs_b, etc. `NET` is fixed but we have a few choices when setting up an experiment.    
    
`RUN`: the top-level components of a system, for example, for GFS, `RUN` can be `gfs`, `gdas`, `enkfgdas`, `ocean`, etc. For RRFS, we may have `rrfs`, `ensrrfs`, etc. This is set automatically in runtime, users don't configure it.    
    
`PDY`: present day in `YYYYMMDD` format   
`cyc`: cycle time in GMT hours, formatted `HH`   
    
`DATAROOT`: Directory containing the working directory, typically `$OPSROOT/tmp` in production. This is usually set as the `stmp` directory in the development machines.    
    
`DATA`: Location of the job working directory, typically `$DATAROOT/$jobid`. In the development configuration, `DATA` can be tweaked to other locations through `util/sideload/launch.sh`. But in J-job and ex-scripts, we should use this variable to access the current working directory for a task in runtime. `DATA` is removed immediately following the completion of a task in operation but at the development stage, users can set `KEEPDATA=YES` to keep `DATA` directories   
    
`HOMErrfs`, `USHrrfs`, `EXECrrfs`, `PARMrrfs`, `SCRIPTSrrfs`, `FIXrrfs`: locations of the rrfs system directories   
    
`COMROOT`: root directory for input/output data for the rrfs system.   
`COMIN`: directory for the current model's input data, typically, `$COMROOT/$NET/$model_ver/$RUN.$PDY`   
`COMOUT`: directory for current model's output data, typically, `$COMROOT/$NET/$model_ver/$RUN.$PDY`     
`COMINgfs`: incoming data from GFS   
`COMINrap`: incoming data from RAP    
`COMINgefs`: incoming data from GEFS    
    
`KEEPDATA`: specifies whether or not the working directory should be kept upon the completion of a job.   

#### 2.3 rrfs-workflow standard variables:
`EXPDIR`:  The experiment directory which contains `rrfs.xml`, `exp.setup` and a `config/` directory   
`VERSION`:  The system version number    
`MACHINE`:  The machine name, such as `jet``hera`, `orion`, `hercules`, all in lower cases    
`TAG`:  Right now, it is only used as a prefix to slurm job names.   
`CDATE`:  Current cycle in `YYYYMMDDHH` format   
`OBSINprepbufr`: the location of incoming prepbufr files   
`ENS_INDEX`: the ensemble index of a task. If this variable exists in runtime, it means this run is for one of the ensembles.

### 3. tips
#### 3.1 `export FCST_ONLY=${FCST_ONLY:-false}`
If `FCST`_ONLY is exported before this line, it will take the predefined values; otherwise, it will take a default value of `false`.    

#### 3.2 Get `PDY` or `cyc` for `CDATE` 
```
CDATE="2024052700"
PDY=${CDATE:0:8}  # eg: 20240527
cyc=${CDATE:8:2}  # eg: 00
```
#### 3.3 Find previous or next few cycles - `NDATE`
`NDATE` should be used if one wants to find the previous or next few cycles. This is more robust than coding a `date` script individually.  
```
module use /PATH_TO_RDASApp/modulefiles  #replace PATH_TO_RDASApp with your actual path
module load RDAS/jet.intel  (or hear.intel)
${NDATE} 003 2024052700  # result: 2024052703
${NDATE} -003 2024052700 # result: 2024052621
```


