> [Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **GliderDataModel API**

# Contents
+ [Introduction](#introduction)
    + [Configuration](#configration)
    + [Parsing Raw Glider Data Files](#parsing-raw-glider-data-files)
    + [Exporting Datasets](#exporting-datasets)
+ [GliderDataModel](#gliderdatamodel)
+ [Utilities](#utilities)

# Introduction
The **gdm** package contains the [GliderDataModel class](#gliderdatamodel), which is responsible for the conversion of a raw glider data file into into either a NetCDF-like [trajectory]() or [trajectoryProfile]() [xarray Dataset](). The following is brief explanation of the process of configuration, parsing and exporting.  Working examples are found in [the Cookbook](https://github.com/kerfoot/gdm/wiki/Cookbook).

## Configuration
The instance is created by specifying a configuration directory that contains up to 4 [yaml]() configuration files:

+ [deployment.yml]()
+ [global_attributes.yml]()
+ [instruments.yml]()
+ [sensor_defs.yml]()

Examples of each of these files can be found [here]().

## Parsing Raw Glider Data Files
Once configured, the instance requires a [pandas DataFrame]() containing the file contents and, optionally, another [pandas DataFrame]() containing indexed profile metadata. The **gdm** package contains routines for parsing the raw data and indexing profiles.  These routines are specific to the glider platform and are found in:

[./gdm/gliders](https://github.com/kerfoot/gdm/tree/main/gdm/gliders)

Parsing routines are currently available for the following glider platforms:

+ [Teledyne Webb Research Slocum Glider](https://github.com/kerfoot/gdm/blob/main/gdm/gliders/slocum.py)

## Exporting Datasets
There are 2 methods that export the data to an [xarray Dataset]():

+ [to_timeseries_dataset()]()
+ [slice_profile_dataset()]()

The objects returned by any of these methods are [xarray Datasets]() which can be used for downstream data processing, analysis or exported to [CF](), [ACDD]() or [IOOS Metadata Profile]() compliant NetCDF files.

Another method:

+ [iter_profiles()]()

returns an iterator to loop through all the profiles, provided via the indexed profile metadata DataFrame, and return an [xarray Dataset]() for each profile.

# GliderDataModel

# Utilities