This page of the wiki clarifies the inputs to all of the functions in datareader.py.

The datareaders.py script reads in and standardizes data from various observation and simulation datasets. It depends on config_dirs_vars.yaml to specify data paths and model-specific variable names. 

## Functions in the script

- **interpret_t0tf(t0,tf):** interprets input dates and generate list of years. Requires two arguments: t0 (start time, in the format of YYYY (int), 'YYYY' (string), or 'YYYY-MM' (string)), tf (end time, same format as t0).
- **standardize_grid(ds):** Standardizes fields by reordering onto lon = (-180,180), lat = (-90,90). It is used inside the functions below.
- **standardize_time(ds,years,months)**: convert any nonstandard time coordinates. Currently only applies corrections to cases where the time axis ranges from 1-12 (months) or where the time axis is in the format YYYYMM (as int, float, or string).
- **read_ensemble(model,expt,var,t0,tf):** reads in model data, assuming directory structure /model/experiment/var/ with all ensemble members located in the same directory. Requires six arguments: model (name of model to be read in), expt (experiment id), var (variable),  t0 (start time), tf (end time).
 - **read_single_file(model,t0,tf):** Reads in the single file at the path specified in the config file. Requires 3 arguments: model (the key used in the config file), t0 (start time), and tf (end time). Strictly speaking this does not need to be model data, it could also be an observation.
- **read_misr(t0,tf):** reads MISR AOD. Requires two arguments: t0 (start time) and tf (end time).   
- **read_modis(sat,t0,tf):** coordinates the reading of MODIS AOD. Comes with a helper function (open_modis_file, see below) for opening single files. Requires three arguments: sat (which satellite, 'Aqua' or 'Terra'), t0 (start time), and tf (end time).     
- **open_modis_file(sat,y,m):** Used inside read_modis() to open individual files. Requires three arguments: sat (which satellite, 'Aqua' or 'Terra'), y (year, taken from t0 and tf), m (month, taken from t0 and tf).    
- **read_midas:** Reads MIDAS DOD (available for 2003-2017). Requires two arguments: t0 (start time) and tf (end time). 
- **read_caliop(sky,daynight,var,t0,tf):** Reads CALIOP AOD and DOD. Comes with two helper functions (open_caliop_file and caliop_fillvals, see below) for opening single files and generating fill values for years without data. Requires five arguments: sky ('AllSky' or 'CloudFree'), daynight ('Day' or 'Night'), var (variable), t0 (start time) and tf (end time). 
- **open_caliop_file(sky,daynight,var,y,m):** Used inside read_caliop() to open individual files. Requires five arguments: sky ('AllSky' or 'CloudFree'), daynight ('Day' or 'Night'), var (variable),  y (year, taken from t0 and tf), m (month, taken from t0 and tf).  
- **caliop_fillvals(ref,y,m,var):** Used inside read_caliop() to open generate full maps of NaN's for months that do not have data available. Requires four arguments: ref (a reference dataset, used to get the dimensions right; taken from the last item in dslist defined in read_caliop()), y (year, taken from t0 and tf), m (month, taken from t0 and tf), and var (variable). 
