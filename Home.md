Welcome to the gdm wiki!

# Contents
- [Background](#background)
- [API](https://github.com/kerfoot/gdm/wiki/GliderDataModel-API)
- [Required Configuration Files](https://github.com/kerfoot/gdm/wiki/GliderDataModel-Configuration-Files)
- [Cookbook](https://github.com/kerfoot/gdm/wiki/Cookbook)
- [Test Data Sets](https://github.com/kerfoot/gdm/wiki/Test-Datasets)
- [Raw Data File Processing](https://github.com/kerfoot/gdm/wiki/Raw-Glider-Data-File-Processing)

## Background
The number of data processing and quality control packages, leveraging the power of [pandas](https://pandas.pydata.org/) and [xarray](http://xarray.pydata.org/), for profiling ocean glider data analysis has grown significantly over the last few years. The parallel, but separate, development of multiple profiling glider platforms and the associated operating systems, has resulted in widely varying native data formats (ASCII, NetCDF, etc.). The development of a common data model will allow users of varying technical backgrounds to harness the power of these community developed toolboxes and accelerate scientific analysis of these data sets.

**gdm** currently supports parsing and importing of the following glider types:
+ [Teledyne Webb Research Corporation Slocum Glider](http://www.teledynemarine.com/slocum-glider)

Intial development focused on the Slocum glider due to the primitive nature of the data collection and storage format. The Slocum glider writes data to files stored onboard the glider in a [proprietary binary format](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer) that are transferred to a shore station, where they are converted to ASCII data tables by means of linux and windows based executables provided by the vendor. This data format stores measurements in a tabular format that is devoid of any meaningful associated metadata ([udunits](https://www.unidata.ucar.edu/software/udunits/) compliant units, [CF standard names](http://cfconventions.org/standard-names.html), etc.) that is not compatible with existing toolboxes.
