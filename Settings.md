## Python Scripts
the majority of the work when data library run is really taking place under this folder. So it is crucial that we under each functions to be able to better debug when issue arise and also figure out ways to improve the existing codebase. Thus I will get into each component of this script in order of their appearance in a normal run with the data library instead of the their listing order in the 

## __init__.py
this is the script set the stage before any data library action takes place. A few purposes in order:

1. load certain functionality such as `rich` and `load_dotenv` for global use. 
2. set the environmental variables for gdal. For more reading on the use of gdal configuration options read [here](https://rasterio.readthedocs.io/en/latest/topics/configuration.html) and [list of available gdal options](https://gdal.org/user/configoptions.html).
3. set up folder structure for local cache test output for certain dataset.

## s3.py
This file includes the all set-up work for connecting to a s3 bucket and also the functions to access the operations involved in the data library works namly `put`, `exists`, `ls`, `info`, `cp`, `rm`, and `mv`. They all have good inline documentations and would not be expanded upon in this section.

## sources.py
This is where the sources of the datasets and there are helpers functions to process. 
### generic_source
This handles the vast majority of data library use cases. It can be broadly broken down into three categories: the s3 public stored flat files, the flat file lives remotely on a site address specified by url, and flat files lives in a local folder. 

### postgres_source
if the file is a living inside a postgres database.

## utils.py
two helpers functions
1. `parse_engine` speciically designed to help handle url for any postgres connection
2. `format_url` handle url from s3 and handle zip file from 


