> [Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **GliderDataModel Configuration Files**

# Configuring the GliderDataModel

# Contents
+ [Introduction](#introduction)
+ [Configuring the Deployment](#deployment-configuration)
+ [Configuring Global Attributes](#global-attribute-configuration)
+ [Configuring instruments](#instrument-configuration)
+ [Configuring variables](#variable-configuration)

## Introduction

Instances of the [GliderDataModel[(https://github.com/kerfoot/gdm/blob/main/gdm/__init__.py#L18) class are created by specifying a single directory containing 4 [yaml](https://yaml.org/) configuration files.  These files contain information and associated metadata for a glider dataset.  Each of the 4 configuration files is discussed below and examples can be found [here](https://github.com/kerfoot/gdm/tree/main/resources/templates/example).

Additional attributes, not already present in any of the following examples, may be added to any of the files noted below.

The [GliderDataModel](https://github.com/kerfoot/gdm/blob/main/gdm/__init__.py#L18) uses these 4 files to create variables and attach additional metadata to the [XArray Dataset](http://xarray.pydata.org/en/stable/generated/xarray.Dataset.html), simplifying the process of creating [CF](), ACDD[] and [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/) compliant NetCDF files.

## Deployment Configuration - deployment.yml

[Example](https://github.com/kerfoot/gdm/blob/main/resources/templates/example/deployment.yml)

The deployment.yml configuration file contains deployment, platform and global attributes specific to the dataset to be processed.  This file is a yaml representation of a python dictionary with the following keys:

+ glider(__string__): the name of the glider
+ global_attributes(__dictionary__): global attributes specific to the dataset that are to be included in any exported xarray Dataset and written to the associated NetCDF files.  Entries in this dictionary are used to update any attributes contained in global_attributes.yml
+ platform(__dictionary__): contains attributes that are attached to the platform variable that is contained in the xarray Dataset.
+ trajectory_name(__string__): the name of the deployment/trajectory.  This value is written to the trajectory variable in the xarray Dataset.
 
## Global Attributes Configuration - global_attributes.yml

[Example](https://github.com/kerfoot/gdm/blob/main/resources/templates/example/global_attributes.yml)

The global_attributes.yml file is a yaml representation of a dictionary containing the Dataset/NetCDF global attributes.  This file typically is used to store global attributes that don't change from dataset to dataset. All attributes contained in this file are updated with the corresponding 'global_attributes' field of the deployment.yml file.

## Instrument Configuration - instruments.yml

[Example](https://github.com/kerfoot/gdm/blob/main/resources/templates/example/instruments.yml)

The instruments.yml file is a yaml representation of a list dictionaries describing all of the instruments contained in the science payload of the glider for the specified dataset.  A Dataset variable is created for each instrument specified in the file. Each dictionary entry __must__ contain the following keys:

+ attrs(__dictionary__): attributes to be attached to the instrument variable.
+ nc_var_name(__string__): the name of the variable to be included in the Dataset.
+ type(__string__): numpy datatype specifying the variable datatype.

A comma-separated list of __nc_var_name__ is created and attached to the platform variable that is included in the Dataset.

## Variable Configuration - sensor_defs.yml

[Example](https://github.com/kerfoot/gdm/blob/main/resources/templates/example/sensor_defs.yml)

The sensor_defs.yml file is a yaml representation of a dictionary mapping the raw sensor/column name to a description of the variable to be included in the xarray Dataset.  Each dictionary entry __must__ contain the following keys:

+ attrs(__dictionary__): attributes to be attached to the variable.
+ nc_var_name(__string__): name of the variable included in the dataset.  The value for this field can be different from the raw sensor/column name and is typically used to rename raw sensors to more appropriate variable names.  For example, sea water temperature is stored as sci_water_temp on the Slocum glider.  This variable can be renamed to _temperature_ by setting nc_var_name: temperature.
+ type(__string__): numpy datdatype specifying the variable datatype.



