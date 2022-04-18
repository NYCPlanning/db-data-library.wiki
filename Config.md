`Config` might seems intimidating with first look but it essentially does one things. It constructed a list of variables from the yml files which are used in the data library [ingest](https://github.com/NYCPlanning/db-data-library/wiki/Ingest) process. 

For some datasets, however, there is additional step for specific datasets when processing is required on the dataset so a python script will get processed to get source type dependent configurations back to ingestor. This is acheived using `@property` decorator function. To read more about @property check out the blog post [here](https://www.programiz.com/python-programming/property). 

## Source Types

the the first items in the source from template determines what the type of source we are getting. It could script, url, or socrata link. 
```python
def source_type(self) -> str:
    """determine the type of the source, either url, socrata or script"""
    template = self.parsed_unrendered_template
    source = template["dataset"]["source"]
    return list(source.keys())[0]
```

Then, if the source has Python script associated with the process, then the script is called in the lines below inside the `compute` function. 

### Python Script

```python
script_name = _config["dataset"]["source"]["script"]
module = importlib.import_module(f"library.script.{script_name}")
scriptor = module.Scriptor(config=config)
url = scriptor.runner()
```

but depending on whether the source or url, their process would be different from the script process. 



## Improvement
it should be noted that this line does not do what it says currently 
```python
        # Validate unparsed, unrendered file
        Validator(self.parsed_unrendered_template)()
```