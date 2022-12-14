There are two config files: `config_setup.yaml` and `config_dirs_vars.yaml`.  This page explains the contents of the config files in more detail, and outlines the assumptions that the data reader makes about the structure of your data directories.

# config_setup.yaml

The config file `config_setup.yaml` is where you determine what gets plotted. It contains two sections: *models* and *setup*.

## config_setup: models 

In this section you list the models you would like to plot. The keys that you use here need to match the keys used in `config_dirs_vars.yaml`, which is where you will provide the paths to the data files. 

  * **ensembles**: the names of models you would like to evaluate, whose data are stored in the /model/experiment/variable/ directory structure described below. All of the folders should be found at the path specified under `ensembles` in `config_dirs_vars.yaml`. This key is named on the assumption that these will be models with ensembles, but that's not actually necessary -- single realizations work just as well. Format: a list of strings (can be empty, but does need to be a list).

  * **singleruns**: the names of models you would like to evaluate, whose data are stored at paths manually specified under `singleruns` in `config_dirs_vars.yaml`. Format: a list of strings (can be empty, but does need to be a list).

  * **experiment**: if `ensembles` is not empty, specify the experiment to be used in the /model/experiment/variable/ directory structure. Currently the Aerosol Diagnostics Tool does not support bridging experiments (eg historical into ssp245) or using different experiments for different models. These are features that could be added in the future. Format: a string (can be empty or blank if `ensembles` is an empty list).

  * **comparemaps**: one of the figures produced by aerosol_diagnostics.py is a 3x3 grid comparing the spatial distribution of AOD (or DOD) in 2 models and 2 observations, and showing the differences between the 4 obs-sim pairs. Here you specify which models, and which variables, you would like to include in this figure. Format: a list of lists, in the format [[model1a,model2a,varA],[model1b,model2b,varB],...]. Can be any length including empty, but must be a list.


## config_setup: setup

In this section you specify some other parameters that are needed. 

  * **year_start**: the year from which to start.  Format: int.
  * **year_end**: the year at which to end (inclusive). Format: int.
  * **variables**: the variables to plot. Current options: `['aod']`, `['dod']`, or `['aod','dod]`. Format: a list of strings.
  * **savename**: the name under which to save the output pdf. Can of course include an absolute or relative path. Format: string ending in '.pdf'


# config_dirs_vars.yaml

The config file `config_dirs_vars.yaml` specifies the paths the datasets you would like to plot, and the variable names used in your model data. 

## config_dirs_vars: directory_path

In this section, input the paths to your data directories, which should be formatted as follows:

  * **ensembles:** location of model output for models listed under 'ensembles' in `config_setup.yaml`. This path should point to a directory that contains model output in the structure /model/experiment/variable/ where *model* is the model name (matching the names specified in `config_setup.yaml`), *experiment* is the experiment name (could also be, e.g., runid model or any other distinction between simulations you have run; note that you need to specify this in `config_setup.yaml` but currently can only specify one experiment at a time), and *variable* is the variable name (which can be either 'aod'/'dod' or the variable used internally by the model and specified under variable_names below). If the simulation is indeed an ensemble, the /.../variable/ directory should contain all realizations together.

 * **modis**: path to MODIS data. This path should point to a directory that contains that contains folders called MOD08_M3/ and/or MYD08_M3/, each of which contains monthly data in a directory structured as /year/month/filename. 'MOD08_M3' and 'MYD08_M3' refer to the gridded L3 monthly atmospheric products from MODIS Terra and Aqua respectively. Currently the Tool only uses MODIS Aqua, but with this arrangement it is easy to add Terra as well. The reasoning behind the directory structure is explained in the overview of the MODIS product.
 
 * **misr**: path to MISR data. All of the MISR data are expected to be lumped together in one directory.
 
 * **caliop**: path to CALIOP (CALIPSO) data. This path should point to a directory that contains folders called *Aerosol_Tropos_\<sky\>_\<daynight\>/* where *sky* is either *AllSky* or *CloudFree* and  *daynight* is either *Day* or *Night*. Within each subdirectory, all files should be lumped together in a common directory. Currently the Tool only plots AllSky Night data but this can be easily changed. 

 * **midas**: path to MIDAS data. This path should point to a directory that contains folders in the structure /year/GRID_RESOLUTION_0.1/, within which all files for the year are found. This directory structure is inherited from the Zenodo repository from which MIDAS data are downloaded.


## config_dirs_vars: single_files

If you have any model data that you would like to analyze which does *not* fit the /model/experiment/variable/ structure (e.g. for single realizations instead of ensembles) enter the paths here as

`key: path`

where `key` matches the name(s) specified under `singleruns` in `config_setup.yaml` and path is the path to that file (including the file name itself).


## config_dirs_vars: variable_name

The Aerosol Diagnostics Tool uses the variable names 'aod' and 'dod' for total and dust aerosol optical depths respectively, and 'lat' and 'lon' for latitude and longitude. If the model simulation data you would like to analyze uses different variable names, specify them here. 

e.g. if you are analyzing CMIP6 data, enter: 

    lat: lat
    lon: lon
    aod: od550aer
    dod: od550dust

Currently, the Tool assumes that all models use the same variable names, which may be a limitation if you wish to compare several different models against each other.

If your model does use the variable names 'aod' and 'dod' you should still enter them, like 'lat' and 'lon' in the example above.

If you are only going to be analyzing one variable, you can fill the other in or leave it blank.