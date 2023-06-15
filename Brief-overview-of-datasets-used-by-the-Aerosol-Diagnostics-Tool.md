This page provides a brief description of observational datasets used by the Aerosol Diagnostics Tool, with an emphasis on where to find the data and official documentation. Notes are also provided on downloading simulated output from CMIP6 experiments using ESGF. 

Contents: 
[MODIS](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#modis), 
[MISR](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#misr), 
[CALIOP](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#modis), 
[MIDAS](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#midas), 
[POLDER-GRASP](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool#polder-grasp), 
and 
[CMIP6 Earth System Models](https://github.com/digbyr/AerosolDiagnosticsTool/wiki/Brief-overview-of-datasets-used-by-the-Aerosol-Diagnostics-Tool/_edit#cmip6-earth-system-models).


# MODIS

MODIS (the MODerate resolution Imaging Spectroradiometer) is a passive imager. It derives total AOD during cloud-free daytime conditions. MODIS AOD is generally biased high relative to AERONET and other remotely sensed products.

* The mission is described here: https://atmosphere-imager.gsfc.nasa.gov/
* The gridded monthly product is described here: https://atmosphere-imager.gsfc.nasa.gov/products/monthly; refer to the Algorithm Overview and Documentation tabs for important information and user guides.

The Aerosol Diagnostics Tool uses AOD from the gridded monthly product. This product combines retrievals derived using the dark target ocean, dark target land, and deep blue land algorithms, described further below. Only the dark target ocean algorithm provides a split into coarse and fine mode AOD, so estimates of particle size (+ by extension, type) are not available over land.

There are two MODIS instruments, mounted on the Terra and Aqua satellites; these are given the codes "MOD" and "MYD" respectively. The gridded atmospheric data products are given the code "08", and monthly temporal resolution is denoted with "_M3", so the Terra and Aqua products are "MOD08_M3" and "MYD08_M3" respectively. The latest version is Collection 6.1. It corrects for calibration drift in Terra among other things.

* Data can be found on the LAADS DAAC: https://ladsweb.modaps.eosdis.nasa.gov/
* Files can be downloaded directly from here: https://ladsweb.modaps.eosdis.nasa.gov/archive/allData/61/
* Guidance on automating the downloading of data is available here: https://ladsweb.modaps.eosdis.nasa.gov/tools-and-services/data-download-scripts/

Note that despite being monthly means, the MODIS files are named according to the year and day, where the day is the numerical value of the day on which the month starts (001, 032, ...). This varies depending on whether or not it is a leap year. 

Brief overview of the AOD algorithms:

* DT-O combines 1 fine + 1 coarse aerosol mode --> contains information on fine mode fraction (FMF)
* DT-L combines premixed fine- and coarse-dominated models, each of which has a prescribed FMF. The fine model fraction is derived but this is not a very good estimate of FMF.
* DB-L prescibes the combination of pre-mixed models, so the FMF is fully prescribed.


# MISR

MISR (the Multi-angle Imaging SpectroRadiometer) is a passive imager. It derives total AOD as well as AOD in 3 particle size bins (r<0.35um, 0.35um<r<0.7um, r>0.7um) and for nonspherical particles, but note that sensitivity to particle size and shape is substantially reduced for AOD<0.2 (ie anywhere except over major source regions). MISR is mounted on Terra and observes a smaller swath within MODIS-Terra. Compared to MODIS it has a smaller footprint and higher resolution. MISR AOD is generally biased low relative to AERONET and other remotely sensed products.

* The MISR project homepage is here: https://misr.jpl.nasa.gov/
* The MISR data homepage is here: https://asdc.larc.nasa.gov/project/MISR

The Aerosol Diagnostics Tool uses the product MIL3MAEN.004 (MISR L3 Monthly Aerosol, netcdf format, v004).

* The product's page is here: https://asdc.larc.nasa.gov/project/MISR/MIL3MAEN_4
* Individual files can be found here: https://asdc.larc.nasa.gov/data/MISR/MIL3MAEN.004/

Individual files can be downloaded one at a time by just click-and-download. You can also order from the data store by starting from the product page (https://asdc.larc.nasa.gov/data/MISR/MIL3MAEN.004/), opening the dropdown menu next to "get dataset," and selecting "earthdata search".

In the earthdata search, filter by time and also F15 (it's something about data stream version; later files only include F15 but early dates have both F15 and F08 and earlier yet is only F08, see e.g. https://www.wcrp-climate.org/documents/WOAP_frascati/trenberth.pdf slide 4)


# CALIOP

CALIOP (the Cloud-Aerosol LIdar with Orthogonal Polarization) is a two-wavelength polarization-sensitive lidar onboard the CALIPSO (Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observation) platform. As an active lidar sensor, CALIOP can measure AOD day and night, and in all sky conditions, although they also publish a cloud-free product. CALIOP AOD is generally biased low relative to AERONET and other remotely sensed products.

* The CALIPSO homepage is here: https://www-calipso.larc.nasa.gov/about/
* Documentation is available here: https://www-calipso.larc.nasa.gov/resources/calipso_users_guide/data_summaries/l3/

The Aerosol Diagnostics Tool uses Level 3 gridded tropospheric aerosol products.

* All level 3 products are found on the NASA EARTHDATA store here: https://asdc.larc.nasa.gov/project/CALIPSO?level=3
* Tropospheric aerosol data are available from:
** https://asdc.larc.nasa.gov/project/CALIPSO/CAL_LID_L3_Tropospheric_APro_AllSky-Standard-V4-20_V4-20 (all-sky product)
** https://asdc.larc.nasa.gov/project/CALIPSO/CAL_LID_L3_Tropospheric_APro_CloudFree-Standard-V4-20_V4-20 (cloud-free product)

To download many files at once:

* Navigate to one of the data product pages above.
* Select "get dataset" from the sidebar.
* Filter by time range, sky conditions, and day or night.
  * Night: lower uncertainty because less background noise
  * Day, clearsky: closest to passive sensor sampling
  * Day+Night, allsky: closest to model sampling
* After applying filters select "download all", edit options in the menu, and select "download data". This brings you to a staging area where you can monitor your order's progress. When it is ready for download they send you a link via email, so you don't need to keep the window open.
You can also download individual files by selecting "direct download" from the dropdown menu.

CALIOP determines aerosol type based on a combination of integrated attenuated backscatter, estimated particulate depolarization ratio, the aerosol layer top and base altitude, and the surface type. Relevant for the Aerosol Diagnostics Tool are the variables:

* AOD_Mean: total AOD
* AOD_Mean_Dust: optical depth from clean dust
* AOD_Mean_Polluted_Dust: optical depth from layers that contain a mixture of dust, pollution, and smoke.

Unfortunately, due to fundamental limitations in what you can distinguish with a lidar, there is no estimate of total dust. Using gridded estimates of AOD_Mean_Dust underestimates the total amount of dust in a region, and the sum of AOD_Mean_Dust and AOD_Mean_Polluted_dust overestimates the total amount.


# MIDAS 

MIDAS (the ModIs Dust AeroSol product) combines observed AOD from MODIS Aqua with the dust-to-total optical depth ratio from MERRA-2 reanalysis to produce estimates of the dust optical depth.

  * the dataset is described in Gkikas et al 2021: https://amt.copernicus.org/articles/14/309/2021/
  * data are available on zenodo: https://zenodo.org/record/4244106#.Y5ekg3bMKMo

The MIDAS dataset is published for 2003-2017, at 0.1deg x 0.1deg x 1day resolution. In the Aerosol Diagnostic Tool these fields get averaged into monthly means for consistency with the other datasets.

Note that while coarse and fine dust optical depth estimates are included in the Zenodo repository, they are under development and are *not* recommended for use (see readme file accompanying the data). Caution is also advised when using the Angstrom exponent fields. The Aerosol Diagnostic Tool exclusively uses the total dust optical depth estimate ("Modis-total-dust-optical-depth-at-550nm").

# POLDER-GRASP

# CMIP6 Earth System Models
Most data from CMIP6 can be found online on ESGF (the Earth System Grid Federation): https://esgf-node.llnl.gov/search/cmip6/

This is a useful but honestly very aggravating site. There is a beta version which is not great but at least an improvement: https://aims2.llnl.gov/search

You need an account to download data (unless that has changed) but accounts are free.

To find data, search in the sidebars for the filters you want. For example, to find CanESM5 AOD you would want:

* Source ID = CanESM5
* Experiment ID = the experiment you want, probably historical or ssp245
* Table ID = AERmon
* Variable = od550aer (or for dust: od550dust)

Sometimes some of the data isn't available. This is just one of the quirks of ESGF. Sometimes you can get around this by selecting "show replicas" but sometimes you just have to come back another day.

When you have selected the files you want and added them to your data cart, you can generate a wget script to download them. If you are working in python 3 you will have to edit it a little bit.

* search for "python" to find the relevant bit of the code
* edit import urllib2 to from urllib.request import urlopen
* edit e = ET.parse(urllib2.urlopen(openid)) to e = ET.parse(urlopen(openid))
* edit print "-s %s -p %s -l %s" % (host, port, username) to print("-s %s -p %s -l %s"%(host, port, username))
* in the line below (break) delete the indents and retype using spaces