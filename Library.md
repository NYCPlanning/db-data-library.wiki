## Library folder
the majority of the work when data library run is really taking place under this folder. So it is crucial that we under each functions to be able to better debug when issue arise and also figure out ways to improve the existing codebase. Thus I will get into each component of this script in order of their appearance in a normal run with the data library instead of the their listing order in the 

## __init__.py
this is the script set the stage before any data library action takes place. A few purposes in order

1. load certain functionality such as `rich` and `load_dotenv` for global use. 
2. set the environmental variables for gdal. For more reading on the use of gdal configuration options read [here](https://rasterio.readthedocs.io/en/latest/topics/configuration.html) and [list of available gdal options](https://gdal.org/user/configoptions.html).
3. set up folder structure for local cache test output for certain dataset.

## 
