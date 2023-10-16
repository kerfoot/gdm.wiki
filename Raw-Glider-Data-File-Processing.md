[Wiki](https://github.com/kerfoot/gdm/wiki) ▸ **Raw Glider Data File Processing**

Outline and description of the steps involved in processin raw Slocum data files. See [Raw Data File Loading and Cleaning](https://github.com/kerfoot/gdm/wiki/Base-Raw-Data-File-Loading-and-Cleaning) for more details of the basic qc applied during file loading. 

# Contents

1. Load the file to a pandas DataFrame
    1. Require __m_present_time__ as the DataFrame index
2. Apply basic quality control processing:
    1. Remove duplicate (__gld___) native sensors
    2. Timestamps
        1. Remove rows with NaN index timestamps
        2. Remove rows with invalid index timestamps (< __gdm.constants.MIN_TIMESTAMP__]
        3. Sort file by index timestamps
        4. Remove duplicate timestamps
        5. Set invalid values for all other timestamps (default units = 'timestmap') to NaN, but keep rows
    3. GPS
        1. Convert all GPS sensors from decimal minutes (DDMM.mm) to decimal degrees (DD.dd)
        2. Add sensors
            1. m_gps_lat -> __measured_latitude__
            2. m_gps_lon -> __measured longitude__
        3. Calculate velocity between acquired GPS fixes and remove rows where the velocity > __gdm.constant.MAX_GPS_SPEED_MS__
    4. Pressure
        1. Convert all native pressure sensors (default units = 'bar') to decibars
        2. Set values in for each sensor to NaN in which the measured value <= __gdm.constants.MIN_PRESSURE_DBAR__

