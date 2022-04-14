## ingest.py

As the name suggested. The ingest handles *getting the dataset from a source*. As simple as it sounds,  this work is one of the most extensive part of the repo. We will dive into the details of how the 

## Class `Ingestor`
the `Ingestor` class object is used to handle the work with a series of class functions to. A notable thing about this class is that most of it is defined with a `translator` wrapper functions. Each translator function is specific type of input format that will return different set of ingesting parameters to the `ingestor` class object. What each of them returned is demonstrated in the snippet below. 


In the translator wrapper function on the other hand, is the general property and functionalities shared between all translator functions. 

### translator wrapper

the properties shared among all, datasets are 

`dstDS`: this is the final destination where the dataset will be eventually sent to

`outputformat`

to use postgres source dataset as example would helps understand what the wrapper function is trying to accomplish

```python
@translator
def postgres(
    self,
    path: str,
    compress: bool = False,
    inplace: bool = False,
    postgres_url: str = None,
    *args,
    **kwargs,
):
    dstDS = postgres_source(postgres_url)
    return dstDS, "PostgreSQL", None, compress, inplace
```

here when the `ingestor` being called for a **postgres source** then the class object would know to return the required parameters as set by either the default values e.g. compress is `False` or the pared postgres link to the database as set by the `dstDS` variable which executed by this snippet below

```python
(dstDS, output_format, output_suffix, compress, inplace) = func(
    self, *args, **kwargs
)
```

However, the complexity of ingesting for data library does not stop here. Because in certain instances, the source data will only need to be properly loaded, has a s3 space set up as its final destination. It will also require certain transformation that is packaged by its designated Python scripts. This is done in the line below and it would require us to understand the Config file in the repo. Feel free to go to the [config wiki page]() now to gain the full knowledge of its working but we will brush it over to tackle the remaining of ingest process. 

```python
c = Config(path, kwargs.get("version", None))
dataset, source, destination, _ = c.compute_parsed
```

When all appropriate parameters are set, then the loading step is run in the script below to run.

```python
gdal.VectorTranslate(
    dstDS,
    srcDS,
    format=output_format,
    layerCreationOptions=destination["options"],
    dstSRS=destination["geometry"]["SRS"],
    srcSRS=source["geometry"]["SRS"],
    geometryType=destination["geometry"]["type"],
    layerName=destination["name"],
    accessMode="overwrite",
    makeValid=True,
    # optional settings
    SQLStatement=sql,
    SQLDialect="sqlite",
    callback=update_progress,
)
```

One notable thing here is this function is run without a return object. THis is because the output will be sent to the dtsDS as function finished running. 



