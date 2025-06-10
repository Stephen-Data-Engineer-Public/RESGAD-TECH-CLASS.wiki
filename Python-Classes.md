# Classes
A class is a blueprint for creating objects that bundle together data (state) and the operations (methods) you can do with that data. Think of a class like a data pipeline template: it defines what steps to include (like extract, transform, load), but doesn’t run until you create a specific instance (like a pipeline for user data or product logs).

```python
class ETLPipeline:
    def __init__(self, source):
        self.source = source

    def extract(self):
        # logic

    def transform(self, data):
        # logic

    def load(self, data):
        # logic

```