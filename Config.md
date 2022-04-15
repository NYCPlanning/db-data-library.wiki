the `class Config` is designed to send around the yaml template. This begins as an exercise to first parse and then render the yml template that are getting passed to it by the ingestor object when the data library action is initiated. 

## config.py

the purpose of config

to [learn more about the @property](https://www.programiz.com/python-programming/property) usage for Python. 

crucial to understand the compute function. 

## Improvement
it should be noted that this line does not do what it says currently 
```python
        # Validate unparsed, unrendered file
        Validator(self.parsed_unrendered_template)()
```