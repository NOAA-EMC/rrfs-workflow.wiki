invariant.nc will be different for different INPUT source models (GFS, GEFS, RAP, etc).

# 1. clone and build rrfs-workflow
# 2. get the grid.nc and graph.info files
There are different methods to generate target `grid.nc` and `graph.info` files.    
This page assumes they are already available, for example `ar3.5km.grid.nc` and `ar3.5km.graph.info`.    
<br>
Copy the files to `rrfs-workflow/fix` as follows:
```
cp ar3.5km.grid.nc to fix/mesh
cp ar3.5km.graph.info to fix/graphinfo
```
Follow [this wiki page](https://github.com/NOAA-EMC/rrfs-workflow/wiki/generate-new-partition-graphinfo-files) to generate graphinfo partition files to be used by `init_atmosphere`.

# 3. Set up an rrfs-workflow experiment for generating `static.nc` and `ugwp_oro_data.nc`
#### 3.1. start from a template exp file, such as exp/exp.conus12km
Set `MESH_NAME`, **`KEEPDATA=YES`**, `COLDSTART_CYCS_DO_DA=true` and other variables as needed and then use `setup_rocoto.py` to set up an experiment

#### 3.2. Modify files under `parm/`
```
wget https://raw.githubusercontent.com/guoqing-noaa/mesh_generation/refs/heads/main/streams.init_atmosphere.static
wget https://raw.githubusercontent.com/guoqing-noaa/mesh_generation/refs/heads/main/namelist.init_atmosphere.static
cp streams.init_atmosphere.static streams.init_atmosphere
vimdiff hrrrv5/namelist.init_atmosphere namelist.init_atmosphere.static
        # modify config_geog_data_path, etc as needed, change hrrrv5 to other physics suite as needed.
```

### 3.3. Modify `scripts/exrrfs_ic.sh`
Find the following line:
```
${cpreq} "${FIXrrfs}/meshes/${MESH_NAME}.static.nc" static.nc
```
replace `static.nc` with `grid.nc`

### 3.4. go to expdir and run the first cycle up to completion of the `ic` task
One may change `cyclethrottle="1"` in rrfs.xml but this is not a must
```
bkg_rrun 202405060000
```

### 3.5. copy `static.nc` and `ugwp_oro_data.nc` out of the IC task run directory
Eg:
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/PR2rrfs-workflow/ea5km/stmp/20240506/rrfs_ic_00_v2.1.2/det/ic_00
cp static.nc $DEST/ar3.5km.static.nc
cp ugwp_oro_data.nc $DEST/ar3.5km.ugwp_oro_data.nc
```

# 4. Generate `invariant.nc`
#### 4.1. Modify files under `parm/`
```
wget https://raw.githubusercontent.com/guoqing-noaa/mesh_generation/refs/heads/main/streams.init_atmosphere.invariant
wget https://raw.githubusercontent.com/guoqing-noaa/mesh_generation/refs/heads/main/namelist.init_atmosphere.invariant
cp streams.init_atmosphere.invariant  streams.init_atmosphere
vimdiff hrrrv5/namelist.init_atmosphere namelist.init_atmosphere.invariant
        # modify config_geog_data_path, etc as needed, change hrrrv5 to other physics suite as needed.
```

### 4.2. revert the previous change to `scripts/exrrfs_ic.sh` in 3.3
```
git checkout scripts/exrrfs_ic.sh
```

### 4.3. go to expdir and rewind/reboot the `ic` task
```
rwind 202405060000 ic
rboot 202405060000 ic
```

### 4.4. copy `invariant.nc` out of the IC task run directory
Eg:
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/PR2rrfs-workflow/ea5km/stmp/20240506/rrfs_ic_00_v2.1.2/det/ic_00
cp invariant.nc $DEST/ar3.5km.invariant.nc_L60_GFS
```

# 5. Generate new bumploc NICAS files
### 5.1. Restore parm/ changes made in previous steps
```
cd parm
git checkout .
```
### 5.2. go to expdir, rewind the `ic` task and run the workflow up to the first jedivar task
Be sure to turn on `COLDSTART_CYCS_DO_DA` to `true` in rrfs.xml
```
rwind 202405060000 ic
bkg_rrun 202405060000
```