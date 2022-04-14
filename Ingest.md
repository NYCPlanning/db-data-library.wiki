## ingest.py

As the name suggested. The ingest handles *getting the dataset from a source*. As simple as it sounds,  this work is one of the most extensive part of the repo. We will dive into the details of how the 

## Class `Ingestor`
the `Ingestor` class object is used to handle the work with a series of class functions to. A notable thing about this class is that most of it is defined with a `translator` wrapper functions. Each translator function is specific type of input format that will return different set of ingesting parameters to the `ingestor` class object. What each of them returned is demonstrated in the snippet below. 

```python
(dstDS, output_format, output_suffix, compress, inplace) = func(
    self, *args, **kwargs
)
```

In the translator wrapper function on the other hand, is the general property and functionalities shared between all translator functions. 

### translator wrapper



