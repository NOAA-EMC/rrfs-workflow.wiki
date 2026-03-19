## 1. `err_exit`
https://github.com/NOAA-EMC/NCEPLIBS-prod_util/pull/73    
Adopting spack-stack.v2.0 will resolve this workaround.

## 2. `MPAS-Model`
Needed extra capabilities: (1). CMake build hotfix;  (2).output at flexible time levels; (3) the top of the gsl/develop branch is NOT preferred (need further physics changes and tests)

## 3. `configure.wps_wcoss2`
WPS build hack for wcoss2

## 4. RDASAPP surface DA
https://github.com/JCSDA-internal/ufo/pull/3622    
Adding T2m into Vadar will resolve this issue.

## 5. RDASApp GSIBEC
No PRs attached    
mpas-jedi and fv3-jedi use different workarouds

## 6. RDASApp direct refl DA
PR merged, Hongli is doing tests to confirm this can be removed.

