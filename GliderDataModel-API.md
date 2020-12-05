> [Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **GliderDataModel API**

# GliderDataModel API

## Contents
+ [Introduction](#introduction)
+ [GliderDataModel](#gliderdatamodel)
+ [Utilities](#utilities)

## Introduction
The **gdm** package contains the [GliderDataModel class](#gliderdatamodel), which is responsible for the conversion of a raw glider data file into into either a NetCDF-like [trajectory]() or [trajectoryProfile]() [xarray Dataset](). The instance is created by specifying a configuration directory that contains up to 4 [yaml]() configuration files:

+ [deployment.yml]()
+ [global_attributes.yml]()
+ [instruments.yml]()
+ [sensor_defs.yml]()

Examples of each of these files can be found [here]().

Once configured, the instance takes a [pandas DataFrame]() containing the file contents and, optionally, another [pandas DataFrame]() containing indexed profile metadata. There are 2 methods that export the data to an [xarray Dataset]():

+ [to_timeseries_dataset()]()
+ [slice_profile_dataset()]()

The objects returned by any of these methods are [xarray Datasets]() which can be used for downstream data processing, analysis or exported to [CF](), [ACDD]() or [IOOS Metadata Profile]() compliant NetCDF files.

Another method:

+ [iter_profiles]()

returns an iterator to loop through all the profiles, provided via the indexed profile metadata DataFrame, and return an [xarray Dataset]() for each profile.

## GliderDataModel

## Utilities