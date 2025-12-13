rrfs-workflow can run on different meshes (or domains).    
By default, it provides `conus3km`, `conus12km` and `na12km` meshes on all supported platforms.    

Besides the above default meshes, so far, it is known that users have been running the following domains, `south3.5km`, `ea5km`, `ar3.5km`, `global-15-3km`, `eu12km`, `sf1km`, etc.

To run a new domain in rrfs-workflow, one will need to prepare the following files under a directory named as `${MESH_NAME}`:
```
${MESH_NAME}.grid.nc
${MESH_NAME}.static.nc
${MESH_NAME}.invariant.nc_L65_GFS
${MESH_NAME}.invariant.nc_L65_GEFS
${MESH_NAME}.ugwp_oro_data.nc
graphinfo/
    ${MESH_NAME}.graph.info
    ${MESH_NAME}.graph.info.xxx
    ......
bumploc/   # if doing 3DEnVAR using bump localizaiton
    
```

Need to add one section into `config_resources/config.meshdep`:
```
  export FCST_DT=25
  export FCST_SUBSTEPS=4
  export FCST_RADT=15
  export UPP_DOMAIN="ar."

  export MPASSIT_NX=6000
  export MPASSIT_NY=4800
  export MPASSIT_DX=3500.0
  export MPASSIT_REF_LAT=40.0
  export MPASSIT_REF_LON=-135.
```