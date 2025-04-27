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

Follow the [Upper Air](https://docs.google.com/document/d/1BD1FMEAItqOOnbNIufdJPze_TixtLnj2oRqs_K8HxEg/edit?tab=t.0) and [surface](https://docs.google.com/document/d/1JKOkB9kZh8L30aVCfL-U3Dp5x28nGgQk9Ov4ovj7Ux4/edit?tab=t.0) instructions to generate verification statistics and load them into the MATS system.   
The following steps are examples for the verification of the above experiment (be sure to replace it with your experiment name).

### 4. Sudo to `role.amb-verif`, create link, and run `process_retro4.pl` `retro2.pl`
You will need to provide the start and end epochs (or start and end seconds since a base epoch) for the PERL script.   
The base epoch used here is `January 1, 1970, at 00:00:00 UTC`.  
To compute the correct epochs for your retro, follow the examples here:
```
date -d '2024-05-06 00:00:00 UTC' +%s
1714953600
date -d '2024-05-12 23:00:00 UTC' +%s
1715554800
```
Now run the following commands
```
sudo su - role.amb-verif
cd  ~role.amb-verif/RR_uaverif/RR_retro
ln -snf /lfs6/BMC/wrfruc/gge/MATS_verification/cyc_noDA    RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA
cd  ..
process_retro4.pl  RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA  1714953600  1715554800  FW-to-Wobus  1


cd ~role.amb-verif/ruc_madis_surface/RR_retro
ln -snf /lfs6/BMC/wrfruc/gge/MATS_verification/cyc_noDA    RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA
cd ..
retro2.pl  RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA  1714953600  1715554800  1

```

### 5. Update the MATS metadata to expedite sending the verification stats to the website
```
~/mats_metadata/update_metadata_upperair.py  RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA
~/mats_metadata/update_metadata_surface.py  RRFSv2_conus_12km_ret_May2024_GE_cyc_noDA
```
and then visit [https://gsl.noaa.gov/mats/upperair/refreshMetadata](https://gsl.noaa.gov/mats/precipitation1hr/refreshMetadata)  and [https://gsl.noaa.gov/mats/surface/refreshMetadata](https://gsl.noaa.gov/mats/precipitation1hr/refreshMetadata)
  
Now you should be able to see your experiment name in the [MATS](https://gsl.noaa.gov/mats/upperair) data source drop-down list.

### 6. Log your experiment in the [RRFSv2 retro Google sheet](https://docs.google.com/spreadsheets/d/1BQRlMFAzUbW98YyZILTKPQAeePOTJL6s5PX4rKzhq0o/edit?gid=0#gid=0) if you have not done so.
FYI, here is the [RRFSv2 retro main documentation](https://docs.google.com/document/d/1IAMoSHkFEoe9_bAqSglz5AvABg-B90fjJu2qqrDF3Og/edit?tab=t.b4se14r5zy6e)