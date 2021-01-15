> [Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **Test Datasets**

Demonstrations of processing package test datasets to NetCDF.

# Contents
+ [ru16-20110810T1330](#ru16-20110810T1330)

## ru16-20110810T1330

Given the following directory structure for this dataset:

        ru16-20110810T1330/
        ├── config
        │   ├── deployment.yml
        │   ├── global_attributes.yml
        │   ├── instruments.yml
        │   └── sensor_defs.yml
        ├── dba
        │   ├── ru16_2011_221_3_0_sbd.dat
        │   ├── ru16_2011_221_4_0_sbd.dat
        │   ├── ru16_2011_221_4_1_sbd.dat
        │   ├── ru16_2011_221_4_2_sbd.dat
        │   ├── ru16_2011_221_4_3_sbd.dat
        │   ├── ru16_2011_221_5_0_sbd.dat
        │   └── ru16_2011_221_6_0_sbd.dat
        └── nc
            ├── ru16_20110810T133153Z_rt.nc
            ├── ru16_20110810T133441Z_rt.nc
            ├── ru16_20110810T133719Z_rt.nc
            ├── ru16_20110810T133923Z_rt.nc
            ├── ru16_20110810T141746Z_rt.nc
            ├── ru16_20110810T142030Z_rt.nc
            ├── ru16_20110810T142332Z_rt.nc
            ├── ru16_20110810T142627Z_rt.nc
            ├── ru16_20110810T142919Z_rt.nc
            ├── ru16_20110810T143231Z_rt.nc
            ...
            ├── ru16_20110810T171621Z_rt.nc
            ├── ru16_20110810T171917Z_rt.nc
            ├── ru16_20110810T172218Z_rt.nc
            ├── ru16_20110810T172522Z_rt.nc
            ├── ru16_20110810T172822Z_rt.nc
            ├── ru16_20110810T173127Z_rt.nc
            ├── ru16_20110810T173438Z_rt.nc
            ├── ru16_20110810T173741Z_rt.nc
            └── ru16_20110810T174039Z_rt.nc  

Execute the following to process all Slocum dba files located in /dba to IOOS Glider DAC compliant NetCDF profile files:

    > cd ./gdm/scripts
    > conda activate gdm
    > slocum_to_nc.py --clobber --profiles -o ../tests/datasets/ru16-20110810T1330/nc ../tests/datasets/ru16-20110810T1330/config ../tests/datasets/ru16-20110810T1330/dba/*.dat

The resulting NetCDF files will be written to ../tests/datasets/ru16-20110810T1330/nc, so if you wish to not clobber them, you can specify an alternate destination via the -o option.
