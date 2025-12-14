rrfs-workflow can run on different meshes (or domains).    
By default, it provides `conus3km`, `conus12km` and `na12km` meshes on all supported platforms.    

Besides the above default meshes, so far, it is known that users have been running the following domains, `south3.5km`, `ea5km`, `ar3.5km`, `global-15-3km`, `eu12km`, `sf1km`, etc.

To add a new domain in rrfs-workflow, one will need to prepare the following files under a directory named as `${MESH_NAME}` and then link this directory to under `FIXrrfs/`:
```
${MESH_NAME}.grid.nc
${MESH_NAME}.static.nc
${MESH_NAME}.invariant.nc_L65_GFS
${MESH_NAME}.invariant.nc_L65_GEFS
${MESH_NAME}.ugwp_oro_data.nc
graphinfo/
    ${MESH_NAME}.graph.info
    ${MESH_NAME}.graph.info.${ranks}
    ......
```
NOTE: follow [this wiki](https://github.com/NOAA-EMC/rrfs-workflow/wiki/Generate-static.nc,-invariant.nc-and-bumploc.nc) to generate `static.nc`, `invariant.nc` and bumploc files when needed.

If doing the ensemble bump localization in the 3DEnVAR part, add the following files:
```
bumploc/
    ${MESH_NAME}_L65_${ranks}_401km11levels/
    ${MESH_NAME}_L65_${ranks2}_401km11levels/
    ......
```
If doing 3DVAR using BUMPBEC, add the following files:
```
static_bec/
    ${MESH_NAME}_L65/
```
NOTE: replace `${MESH_NAME}` with the actual value, `${ranks}` with the number of MPI ranks, `L65` with the actual vertical levels.


In rrfs-workflow, need to add one section into `config_resources/config.meshdep`. Here is an example:
```
elif [[ ${MESH_NAME} == "ar3.5km" ]]; then
  export FCST_DT=25
  export FCST_SUBSTEPS=4
  export FCST_RADT=15
  export UPP_DOMAIN="ar."

  export MPASSIT_NX=6000
  export MPASSIT_NY=4800
  export MPASSIT_DX=3500.0
  export MPASSIT_REF_LAT=40.0
  export MPASSIT_REF_LON=-135.

  # If using GSIBEC, need the following parameters
  export GSIBEC_NLAT=694
  export GSIBEC_NLON=885
  export GSIBEC_NORTH_POLE_LAT=49.987873
  export GSIBEC_NORTH_POLE_LON=44.500000
  export GSIBEC_LON_START=-27.757600
  export GSIBEC_LON_END=27.757600
  export GSIBEC_LAT_START=-21.760200
  export GSIBEC_LAT_END=21.760200
```
Note: Reference [this page](https://pydamonitor.github.io/docs/notebooks/mpas_rotated_lonlat.html) on how to generate the GSIBEC related parameters.