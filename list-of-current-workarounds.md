## 1. `err_exit`
https://github.com/NOAA-EMC/NCEPLIBS-prod_util/pull/73    
Adopting spack-stack.v2.0 will resolve this workaround.

## 2. `MPAS-Model`
This is a separate branch which contains the following extra capabilities: (1). CMake build hotfix;  (2).output at flexible time levels;

## 3. `configure.wps_wcoss2`
WPS build hack for wcoss2

## 4. RDASApp GSIBEC
No PRs attached    
mpas-jedi and fv3-jedi use different workarounds (3 files are different)

## 5. RDASAPP surface DA
https://github.com/JCSDA-internal/ufo/pull/3622    
Adding T2m into Vadar will resolve this issue.

## 6. RDASApp direct refl DA
PR merged, Hongli is doing tests to confirm this can be removed.

# local changes
## `stream_list.atmosphere.da_state`
RRFSv2X uses a local version to reduce the file size of mpasout files.