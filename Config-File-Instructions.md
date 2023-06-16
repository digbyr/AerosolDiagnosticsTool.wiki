There are three config files: `config.yaml`, `datapaths.yaml`, and `modelvars.yaml`.  This page explains the contents of the config files in more detail, and outlines the assumptions that the data reader makes about the structure of your data directories.

# config.yaml

The file `config.yaml` is where you determine what gets plotted. Its contents include:

  * **varlist**: The list of variables you would like to plot. Can be `['aod','aaod','ae','dod']` or a subset thereof. Format: list of strings.

  * **figs_to_plot**: The list of figures you would like to plot. Can be `['seasonal_maps','compare_global','compare_landocn']` or a subset thereof. Recommendation: start with `['seasonal_maps','compare_global']`; I rarely use `compare_landocn` and it is not as polished as the other scripts. It also requires some extra inputs, see documentation (coming soon). Format: list of strings.

  * **figtag**: An identifying tag that will be used in naming the output pdfs. (For compare_global and compare_landocn only; the seasonal_maps file is named after the model plotted. See [overview instructions](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Running-the-AerosolDiagnosticsTool) for more details.) 

  * **y0**, **yf**: the year from which to start and at which to end (inclusive).  Format: int.

  * **ens_models**: the names of models you would like to evaluate, whose data are stored in the /model/experiment/variable/ directory structure described below. All of the folders should be found at the path specified under `model_ensembles` in `datapaths.yaml`. The ensembles listed here will be plotted as an ensemble median and 5th-to-95th-percentile spread. Format: a list of strings (can be empty, but does need to be a list).

  * **ens_expts**: the experiment that you would like to evaluate for each of the models in `ens_models`. Currently the Aerosol Diagnostics Tool does not support bridging experiments (eg historical into ssp245) although this is a feature that could be added in the future.

  * **ind_models**: the names of models you would like to evaluate, whose data are stored in the /model/runid/ directory structure described below. All of the folders should be found at the path specified under `model_singles` in `datapaths.yaml`. The models listed here will be interpreted as single realizations and plotted as single lines. Format: a list of strings (can be empty, but does need to be a list).

  * **ind_runids**: the runids you would like to evaluate, which have been simulated with the models listed under `ind_models`. Format: a list of strings (can be empty, but does need to be a list).

  * **models_to_map**, **modeltags_to_map**: models and their "tags" (experiment for ensembles, runid for single realizations) for which to plot seasonal maps. Format: a list of strings (can be empty, but does need to be a list).



# datapaths.yaml

The config file `datapaths.yaml` specifies the paths to the datasets you would like to plot. They should be formatted as follows:

  * **model_ensembles:** location of model output for models+experiments listed under `ens_models` and `ens_expts` in `config.yaml`. This path should point to a directory that contains model output in the structure /model/experiment/variable/ where *model* is the model name (matching the names specified in `config.yaml`), *experiment* is the experiment name (could also be, e.g., runid model or any other distinction between simulations you have run; note that you need to specify this in `config.yaml` but currently can only specify one experiment at a time), and *variable* is the variable name (which can be either 'aod'/etc or the variable used internally by the model and specified in `modelvars.yaml`). If the simulation is indeed an ensemble, the /.../variable/ directory should contain all realizations together.

  * **model_singles:** location of model output for models+runids listed under `ind_models` and `ind_runids` in `config.yaml`. This path should point to a directory that contains model output in the structure /model/runid/ where *model* is the model name (matching the names specified in `config.yaml`), *runid* is the runid or some other indicator of the simulation, the /model/runid/ directory should contain all variables together. This format is intended for models that have only a single realization; for ensembles, use model_ensembles above.
 
 * **misr**: path to MISR data. All of the MISR data are expected to be lumped together in one directory.
 
 * **modis-aqua** and **modis-terra**: paths to MODIS data from Aqua and Terra respectively. Currently the Tool only uses MODIS Aqua, but with this arrangement it is easy to add Terra as well. Within each folder, all of the data are expected to be lumped together in one directory.

 * **caliop**: path to CALIOP (CALIPSO) data. This path should point to a directory that contains folders called *Aerosol_Tropos_\<sky\>_\<daynight\>/* where *sky* is either *AllSky* or *CloudFree* and  *daynight* is either *Day* or *Night*. Within each subdirectory, all files should be lumped together in a common directory. Currently the Tool only plots AllSky Night data but this can be easily changed. 

 * **midas**: path to MIDAS data. This path should point to a directory that contains folders in the structure /year/GRID_RESOLUTION_0.1/, within which all files for the year are found. This directory structure is inherited from the Zenodo repository from which MIDAS data are downloaded.

 * **polder**: path to POLDER-GRASP data. All of the POLDER-GRASP data are expected to be lumped together in one directory. We recommend using the "components" dataset (see [documentation](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#polder-grasp)), so if you have multiple POLDER datasets this path may look something like /main_data_dir/POLDER-GRASP/monthly/components/.


# modelvars.yaml

The Aerosol Diagnostics Tool uses the variable names 'aod', 'aaod', and 'dod' for total, absorbing, and dust aerosol optical depths respectively, 'ae' for angstrom exponent, and 'lat' and 'lon' for latitude and longitude. If the model simulation data you would like to analyze uses different variable names, specify them here. 

e.g. if you are analyzing CMIP6 data, enter: 

    lat: lat
    lon: lon
    aod: od550aer
    aaod: abs550aer
    dod: od550dust
    ae: ae

Additionally, if you are going to run the land-vs-ocean plots, you will need to include the landmask variable: 

    lndmsk: sftlf

Currently, the Tool assumes that all models use the same variable names, which may be a limitation if you wish to compare several different models against each other.

If your model does use the variable names 'aod', 'aaod', 'ae', and 'dod', you should can enter them, like 'lat', 'lon', and 'ae' in the example above, or you can leave them blank. Similarly, if you are only going to be analyzing one variable, you can fill the others in or leave them blank.