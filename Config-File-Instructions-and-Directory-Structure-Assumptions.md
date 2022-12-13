The config file `config_dirs_vars.yaml` specifies the paths the datasets you would like to plot, and the variable names used in your model data. This page explains the contents of the config file in more detail, and outlines the assumptions that the data reader makes about the structure of your data directories.

## directory_path

In this section, input the paths to your data directories, which should be formatted as follows:

  * **ensembles:** location of model output for models listed under 'ensembles' in `aerosol_diagnostics.py`. This path should point to a directory that contains model output in the structure /model/experiment/variable/ where *model* is the model name (matching the names listed under `ensembles`), *experiment* is the experiment name (could also be, e.g., runid model or any other distinction between simulations you have run; note that you need to specify this in `aerosol_diagnostics.py` but currently can only specify one experiment at a time), and *variable* is the variable name (which can be either 'aod'/'dod' or the variable used internally by the model and specified under variable_names below). If the simulation is indeed an ensemble, the /.../variable/ directory should contain all realizat ions together.

 * **modis**: path to MODIS data. This path should point to a directory that contains that contains folders called MOD08_M3/ and/or MYD08_M3/, each of which contains monthly data in a directory structured as /year/month/filename. 'MOD08_M3' and 'MYD08_M3' refer to the gridded L3 monthly atmospheric products from MODIS Terra and Aqua respectively. Currently the Tool only uses MODIS Aqua, but with this arrangement it is easy to add Terra as well. The reasoning behind the directory structure is explained in the overview of the MODIS product.
 
 * **misr**: path to MISR data. All of the MISR data are expected to be lumped together in one directory.
 
 * **caliop**: path to CALIOP (CALIPSO) data. This path should point to a directory that contains folders called *Aerosol_Tropos_\<sky\>_\<daynight\>/* where *sky* is either *AllSky* or *CloudFree* and  *daynight* is either *Day* or *Night*. Within each subdirectory, all files should be lumped together in a common directory. Currently the Tool only plots AllSky Night data but this can be easily changed. 

 * **midas**: path to MIDAS data. This path should point to a directory that contains folders in the structure /year/GRID_RESOLUTION_0.1/, within which all files for the year are found. This directory structure is inherited from the Zenodo repository from which MIDAS data are downloaded.


## single_files

If you have any model data that you would like to analyze which does *not* fit the /model/experiment/variable/ structure (e.g. for single realizations instead of ensembles) enter the paths here as

`key: path`

where `key` matches the name(s) specified under `singleruns` in aerosol_diagnostics.py and path is the path to that file (including the file name itself).


## variable_name

The Aerosol Diagnostics Tool uses the variable names 'aod' and 'dod' for total and dust aerosol optical depths respectively, and 'lat' and 'lon' for latitude and longitude. If the model simulation data you would like to analyze uses different variable names, specify them here. 

e.g. if you are analyzing CMIP6 data, enter: 

    lat: lat
    lon: lon
    aod: od550aer
    dod: od550dust

Currently, the Tool assumes that all models use the same variable names, which may be a limitation if you wish to compare several different models against each other.

If your model does use the variable names 'aod' and 'dod' you should still enter them, like 'lat' and 'lon' in the example above.

If you are only going to be analyzing one variable, you can fill the other in or leave it blank.