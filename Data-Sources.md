## Previous Exposure Assessments
* METEOR - https://meteor-project.org/data - The data presents the estimated number of buildings, building area, and rebuilding value at a 15-arcsecond grid resolution (approximately 500 meters at the equator)
* GEM Global Exposure Database - https://storage.globalquakemodel.org/what/physical-integrated-risk/exposure-database/ - Focusses on Earthquake exposure, data available through OpenQuake https://www.globalquakemodel.org/tools-products
* Sendai 2015 - https://www.preventionweb.net/files/43291_sendaiframeworkfordrren.pdf - Dry AF

## Earth Observation Data
* ESA's Sentinels - https://scihub.copernicus.eu/dhus/#/home - Medium resolution data but free!
  * 1 - SAR (Synthetic Aperture Radar) 10-40m resolution (since 2014), time-series repeated data
  * 2 - Multi-spectral camera (spatial res. 10m since 2016) - not as good as commercial down to 1m, time-series repeated data
  * 3 & 6 - Less useful with focus on ocean (maybe useful for island risks?) - Thermal data from 3?
  * 5 - Less useful with focus on atmosphere (useful relating to climate risks?)
* Other ESA datasets - https://earth.esa.int/eogateway/search?text=&category=Data&
* LandSat 8 - 30m resolution - worse resolution than Sentinel but since 2013
* Modelling Exposure Through Earth Observation Routines (METEOR) https://meteor-project.org/data, https://meteor-project.org/documents/AGU_iPosterSessions.pdf page 10

* High-Res Disaster Imagery
   * xBD dataset - https://xview2.org/dataset - labelled building damage dataset (no damage to destroyed) - localised data for 50 events (biased to US). Obtained from https://www.maxar.com/open-data

* Non-free high-res
   * [Free sample data from Planet's SkySat](https://info.planet.com/download-free-high-resolution-skysat-image-samples/?utm_source=pulse&utm_medium=social&utm_campaign=get-high-res-sample)

* Other datasets: https://github.com/robmarkcole/satellite-image-deep-learning

* Descartes Labs platform: https://docs.descarteslabs.com/


### Google Earth Engine layers
* High-Resolution Imagery
   * NAIP: National Agriculture Imagery Program, 1m resolution - 2003-2019 coverage - US only
   * Planet SkySat Public Ortho Imagery, 0.8m - Very small sample patches over cities worldwide
* Mid-resolution repeated imagery (time-dependent)
   * LandSat - 30m resolution - worldwide every 2 weeks - since 1999
   * Sentinel - 10m resolution - worldwide every 10 days - since 2015

### Benchmark Datasets
* SARptical, SEN12MS, DynamicEarthNet
* https://www.bgu.tum.de/en/lmf/research/datasets/tum-dlr-multimodal/ - 

* https://www.descarteslabs.com/standard-data-products/

## Ground Data
### Buildings databases
* https://3d.bk.tudelft.nl/opendata/opencities/
* Open Street Map building footprints - openstreetmap.org
* https://www.bgu.tum.de/lmf/research/building-footprint-extraction-using-deep-learning/

### Environmental
* EM-DAT disaster database - https://public.emdat.be/data (You have to register but it's free) - Select disaster type, location and time period and it will download an Excel file
* Global Earthquake Model initiative: https://storage.globalquakemodel.org/what/physical-integrated-risk/exposure-database/

### Socio-Economic
* World Bank - https://databank.worldbank.org/source/world-development-indicators/preview/on - Vast array of data since 1960 on country-wide measures (maybe not local enough?)
* Human mobility insights https://www.unacast.com/
