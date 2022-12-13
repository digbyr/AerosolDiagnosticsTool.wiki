# first_sample_script.ipynb
This script compares AOD from CanESM5 (version 5.0) and the MODIS and MISR satellites. The main script makes 3 types of figures (maps, timeseries, and zonal means) which are a good starting place for beginning to develop diagnostics.  
## Fuctions in the script
- **gather_data()**: reads in datasets using functions defined in datareader.py. Simulation datasets and observation datasets are returned.    
- **plot_map()**: plots maps for CanESM5 data.    
- **plot_timeseries_seasons_combined()**: plots timeseries of global means for simulation and observation data.  
- **plot_zonal_mean()**: plots zonal means for simulation and observation data.  

# diagnostics_aod_dod.ipynb
The script makes 3 types of figures, including spatial maps: 1 model vs 2 obs, any var; timeseries of global means (any number of models and obs); zonal means (any number of models and obs).
## Functions in the script
- **gather_data()**: reads in datasets using functions defined in datareader.py. Simulation and observation datasets for AOD and DOD are returned.       
- **plot_maps_1model(model,var)**: plots spatial maps for one model data. Expects two arguments, model (type of model) and var (aod or dod).   
- **plot_maps_comparisons(model1,model2,obs1,obs2,var)**: plots spatial maps for two model datasets and two observation datasets. Expects five arguments, model1 and model2 are the two model datasets, obs1 and obs2 are two observation datasets, var is the variable considered (aod or dod).    
- **plot_timeseries_seasons_combined(var)**: plots timeseries of global means for any number of models and observations. Expects one argument, var (aod or dod).   
- **plot_zonal_mean(var)**: plots zonal means for any number of models and observations. Expects one argument, var (aod or dod).