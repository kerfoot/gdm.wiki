> [Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **Base Raw Data File Loading and Cleaning**

# Base Raw Data File Loading and Cleaning

Outline of the steps involved in loading a raw Slocum glider data file and applying basic quality control on the resulting DataFrame.

## Processing Steps

+ [Added Sensors](#added-sensors)
+ [Dinkum to DataFrame](#dinkum-to-dataframe)
+ [Optionally Remove gld Duplicate Sensors](#remove-gld-duplicate-sensors)
+ [Timestamps](#timestamps)
+ [GPS](#gps)
+ [Pressure](#pressure)
+ [CTD](#ctd)
+ [Derive Parameters](#derive-parameters)
+ [Variable Naming Conventions](#variable-naming-conventions)

### Added Sensors
- __segment__: GLIDER-YYYY-JULIANDAY-MISSION-SEGMENT filename
- __the8x3_filename__: NNNNNNNN filename
- __measured_latitude__: Validated GPS latitudes from m_gps_lat
- __measured_longitude__: Validated GPS longitude from m_gps_lon

### Dinkum to DataFrame
- [x] gdm.gliders.readers.slocum.dinkum_to_df()
- [x] Segment -> segment_filename_0
   - gdm.gliders.readers.slocum.dinkum_to_df()
- [x] the8x3_filename
   - gdm.gliders.readers.slocum.dinkum_to_df()

### Remove gld Duplicate Sensors
- [x] optional

### Timestamps

1. Index/Unlimited Dimension
   1. Required sensor: __m_present_time__
   2. Processing
      - [x] Remove rows with invalid timestamps (i.e.: < '2000-01-01T00:00:00Z')
      - [x] Ascending sort
      - [x] Remove rows with duplicate timestamps
2. Other instrument timestamp sensors   
   1. Optional sensors
      1. sci_m_present_time
      2. Instrument timestamps
   2. Processing
      - [x] Set invalid values to NaT
      
### GPS

1. Sensors
   1. m_gps_lat
   2. m_gps_lon
   3. m_lat
   4. m_lon
   5. m_wpt_lat
   6. m_wpt_lon
2. Processing
   - [x] Convert DDMM.mm to DD.dd
   - [x] Set invalid values to NaN
3. Create new sensor names and store measured GPS fixes in them
   - [x] m_gps_lat -> measured_latitude
   - [x] m_gps_lon -> measured_longitude
4. Location check
   - [x] Set invalid values to NaN

### Pressure

1. Sensors
   1. sci_water_pressure
   2. sci_water_pressure2
   3. m_pressure
   4. sci_rbrctd_*
2. Processing
   - [x] Convert bars to decibars
   - [x] Set invalid values to NaN
      1. p <= MIN_PRESSURE_DBAR
   
### CTD
1. Determine CTD types
   - [x] rbr
   - [x] seabird
2. Processing
   - [ ] seabird: Set all default value triplets (P,T,C) to NaN
3. Calculate CTD parameters
   - [ ] Depth
   - [ ] Conductivity if rbr CTD
   - [ ] Salinity
   - [ ] Density
   - [ ] Potential Density
   - [ ] Potential Temperature
   - [ ] Vertical Velocity

### Derive Parameters
1. Profiles
   - [ ] Dive Phase
   - [ ] Profile Number

### Variable naming conventions
1. Raw/Measured
   - [ ] sci_water_temp -> temperature_raw
   - [ ] sci_water_cond -> conductivity_raw