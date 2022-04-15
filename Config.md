the `class Config` is designed to send around the yaml template. This begins as an exercise to first parse and then render the yml template that are getting passed to it by the ingestor object when the data library action is initiated. 

## config.py

the purpose of config

to [learn more about the @property](https://www.programiz.com/python-programming/property) usage for Python. 

the the first items in the source from template determines what the type of source we are getting. It could script, url, or socrata link. 
```python
def source_type(self) -> str:
    """determine the type of the source, either url, socrata or script"""
    template = self.parsed_unrendered_template
    source = template["dataset"]["source"]
    return list(source.keys())[0]
```

Then, if the source has Python script associated with the process, then the script is called in the lines below inside the `compute` function. 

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