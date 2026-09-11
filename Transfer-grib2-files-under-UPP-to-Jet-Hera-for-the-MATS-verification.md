_The official MATS documentation is hosted on a [NOAA-GSL repository website](https://effective-chainsaw-mwovpgw.pages.github.io/), which is accessible to `github.com/NOAA-GSL` members. Efforts are underway to make the documentation publicly available in the near future._

#### NOTE: MATS retro name cannot exceed 46 characters otherwise at least surface verification will fail

### 1. Tar all UPP directories, preserving the links
```
# go to the COMROOT
cd /gpfs/f6/bil-fire10-oar/world-shared/gge/OPSROOT/cyc_noDA/com/rrfs/v2.1.0
tar -cvf cyc_noDA.tar rrfs.*/*/upp
```

### 2. Create a directory in your account on Jet/Hera and transfer the tar file there
The tarball file is around 114 GB. There are a few ways to transfer the file. But it is recommended to use [Globus](https://www.globus.org/). You may find the Globus instruction at [the RDHPCS wiki here](https://docs.rdhpcs.noaa.gov/data/globus_online_data_transfer.html)

### 3. Untar the tarball 
```
cd cyc_noDA
tar -xvf cyc_noDA.tar
rm cyc_noDA.tar
```

Follow the [Upper Air/ RAOBs](https://docs.google.com/document/d/1BD1FMEAItqOOnbNIufdJPze_TixtLnj2oRqs_K8HxEg/edit?tab=t.0), [surface](https://docs.google.com/document/d/1JKOkB9kZh8L30aVCfL-U3Dp5x28nGgQk9Ov4ovj7Ux4/edit?tab=t.0), [Upper Air/ AMDAR](https://docs.google.com/document/d/1BNJIe5CLYXQ1PA37sASKVHnpRcHS2V1GAe4kq5GgXtU/edit?tab=t.0), [SURFRAD](https://docs.google.com/document/d/1zc9M1WKRIyR8z7a56ROhiWTPCbF5zg0HGXsSDBl0tCw/edit?tab=t.0), [C&V(ceiling and visibility)](https://docs.google.com/document/d/1UCZ7_dJYNkpKVdiaXVlUqUvveWHkR5EfDvFvKnpXoQM/edit?tab=t.0), and [MRMS QPE](https://docs.google.com/document/d/1zDURN0S0ndTcRadMIogfpCTOPGCrSswdE6o2oIXOfhw/edit?tab=t.0) instructions to generate verification statistics and load them into the MATS system.   
The following steps are examples for the verification of the above experiment (be sure to replace it with your experiment name).

### 4. Sudo to `role.amb-verif`, enter corresponding directories, create links, and then run verification scripts.
You will need to provide the start and end epochs (or start and end seconds since a base epoch) for the scripts.   
The base epoch used here is `January 1, 1970, at 00:00:00 UTC`.  
To compute the correct epochs for your retro, follow the examples here:
```
date -d '2024-05-06 00:00:00 UTC' +%s
1714953600
date -d '2024-05-12 23:00:00 UTC' +%s
1715554800
```
Now run the following commands (replace `retroDIR` and `expName` with yours):  
*(note: role.amb-verif uses `tcsh`)*
```
sudo su - role.amb-verif

set retroDIR="/lfs6/BMC/wrfruc/gge/MATS_verification/cyc_noDA"
set expName="RRFSv2_conus_12km_ret_May2024_my_exp_name"
set start_epoch=1714953600
set end_epoch=1715554800


# Upper Air Radiosonde
cd  ~role.amb-verif/RR_uaverif/RR_retro
ln -snf ${retroDIR}  ${expName}
cd  ..
process_retro4.pl  ${expName}  ${start_epoch} ${end_epoch}  FW-to-Wobus  1


# Surface
cd ~role.amb-verif/ruc_madis_surface/RR_retro
ln -snf ${retroDIR}  ${expName}
cd ..
retro2.pl  ${expName}  ${start_epoch} ${end_epoch}  1   


# Aircraft
cd ~role.amb-verif/acars_RR/retro_runs
ln -snf ${retroDIR} ${expName}
cd ..
cp fcst_lens_template ${expName}_fcst_lens
./gen_retro_acars_stats3.pl ${expName} ${start_epoch} ${end_epoch} 37 1
./load_acars_model_data_retro2.pl


# SURFRAD
set max_forecast_hours=12
cd ~role.amb-verif/surfrad3/retro
ln -snf ${retroDIR} ${expName}
cd ..
./gen_surfrad.tcsh ${start_epoch} ${end_epoch} 1 ${max_forecast_hours} ${expName}


# Ceiling
/home/role.amb-verif/ceiling/get_ceil_obs_retro.pl ${start_epoch} ${end_epoch}
cd /home/role.amb-verif/ceiling/retro_data
ln -snf ${retroDIR} ${expName}

/home/role.amb-verif/ceiling/ceil_driver_retro.pl ${expName} ${start_epoch} ${end_epoch} 1
#/home/role.amb-verif/ceiling/ceil_driver_retro_exp_diag.pl ${expName} ${start_epoch} ${end_epoch} 1  #experimental ceiling diagnostic #1
#/home/role.amb-verif/ceiling/ceil_driver_retro_exp_diag2.pl ${expName} ${start_epoch} ${end_epoch} 1 #experimental ceiling diagnostic #2


# Visibility
/home/role.amb-verif/visibility/get_vis_obs_retro.pl ${start_epoch} ${end_epoch}
cd /home/role.amb-verif/visibility/retro_data
ln -snf ${retroDIR} ${expName}
/home/role.amb-verif/visibility/retro_driver.tcsh ${expName} ${start_epoch} ${end_epoch} 1

# Radar Reflectivity
# 1. make a copies of both the rocoto XML file, cref_retro_mpas.xml, and the submission script, submit_cref_retro from /home/role.amb-verif/VERIF/xml/retro to some directory of your own, e.g, /home/role.amb-verif/Junjun.Hu

  set crefVerifDIR="/home/role.amb-verif/Junjun.Hu"
  cp /home/role.amb-verif/VERIF/xml/retro/cref_retro_mpas.xml  ${crefVerifDIR}/cref_retro.xml
  cp /home/role.amb-verif/VERIF/xml/retro/submit_cref_retro  ${crefVerifDIR}/

# 2. modify line 35, line 38, and line 91 if necessary of cref_retro.xml
     1) line 35 RRFSV2_CONUS_3KM_EXP, the ${expName}, note "RRFSv2_conus_*km_ret_" is not included.
        i.e. if your ${expName} is RRFSv2_conus_12km_ret_May2024_my_exp_name, put my_exp_name.
     2) line 38 RRFSV2_CONUS_3KM_DIR, the working directory, i.e. your ${retroDIR}
     3) line 91 <cycledef group="1hr>, the begin and end time.  

# 3. modify submit_cref_retro to the rocoto exact xml and db file.   

# 4. put submit_cref_retro in crontab to run.  
  
```

### 5. Update the MATS metadata to expedite sending the verification stats to the website
```
~/mats_metadata/update_metadata_upperair.py  ${expName}
~/mats_metadata/update_metadata_surface.py  ${expName}
~/mats_metadata/update_metadata_aircraft.py ${expName}
~/mats_metadata/update_metadata_surfrad.py ${expName}
~/mats_metadata/update_metadata_visibility.py ${expName}
~/mats_metadata/update_metadata_ceiling.py ${expName}
~/mats_metadata/update_metadata_cref.py ${expName}
```
and then visit the following urls to refresh corresponding MATS metadata:    
[UpperAir](https://gsl.noaa.gov/mats/upperair/refreshMetadata), [Surface](https://gsl.noaa.gov/mats/surface/refreshMetadata), [SURFRAD](https://gsl.noaa.gov/mats/surfrad/refreshMetadata), [C&V](https://gsl.noaa.gov/mats/ceil-vis/refreshMetadata) and [MRMS QPE](https://gsl.noaa.gov/mats/precipitation1hr/refreshMetadata)
  
Now you should be able to see your experiment name in the https://gsl.noaa.gov/mats/ data source drop-down list.

### 6. Log your experiment in the [RRFSv2 retro Google sheet](https://docs.google.com/spreadsheets/d/1BQRlMFAzUbW98YyZILTKPQAeePOTJL6s5PX4rKzhq0o/edit?gid=1924288146#gid=1924288146) if you have not done so.
FYI, here is the MAIN google sheet [RRFSv2 retro Google sheet](https://docs.google.com/spreadsheets/d/1BQRlMFAzUbW98YyZILTKPQAeePOTJL6s5PX4rKzhq0o/edit?gid=1924288146#gid=1924288146)
and here is the [RRFSv2 retro planning documentation](https://docs.google.com/document/d/1IAMoSHkFEoe9_bAqSglz5AvABg-B90fjJu2qqrDF3Og/edit?tab=t.b4se14r5zy6e)