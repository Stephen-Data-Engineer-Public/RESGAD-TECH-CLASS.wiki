# Batch Processing using Python!
This example demonstrates a basic ETL (Extract, Transform, Load) process using batch ingestion in Python.
It generates random sample data, processes it in chunks (batches), applies a simple transformation to each record, and loads the results into a Pandas DataFrame for display.

![image](https://github.com/user-attachments/assets/abf8f61f-beca-4662-8d8f-a4f0ea093cae)

### Below is a high-level overview of the key functions used in this ETL pipeline:

- **`generate_sample_data(num_records)`**  
  Creates a list of mock records, each with a random `id` and `value`. This simulates incoming raw data.

- **`process_in_batches(data, batch_size)`**  
  Splits the full dataset into smaller chunks (batches) of size `batch_size` using a generator.

- **`transform_data(batch)`**  
  Transforms each record in a batch by adding a new field `transformed_value` (`value × 1.1`).

- **`load_data(batch)`**  
  Simulates loading the transformed records into a database by printing them to the console.

- **`main()`**  
  Orchestrates the ETL flow: generates data, processes it in batches, transforms each batch, and "loads" it.

------
### **Generate Sample Data Function**

```python
import random
import uuid

def generate_sample_data():
  data = []
  for i in range(100):
    record = {
        "id": str(uuid.uuid4()),
        "value": random.random()            
    }
    data.append(record)
  return data
```
**Sample Data Generator Function Design Considerations:**
When building a function to generate sample data, it’s important to consider structure, flexibility, and practical processing needs. Here's a breakdown of the design choices we made:

**1. Data Structure Choice**
Each data record is represented as a Python dictionary, storing key-value pairs. This mirrors tabular data with named columns, making records self-describing and easy to manipulate or convert.

**2. Flexible Record Count**
The function accepts a `num_records` parameter, allowing you to specify how many records to generate. We enforce a cap of 200 records to keep resource usage reasonable.

**3. Using a List as a Container**
All generated records are stored in a list, which maintains order and facilitates iteration, slicing, and batch processing — crucial for downstream tasks like transformation or loading.

**4. Record Generation Loop**
A simple `for` loop runs for the requested number of records, appending newly created dictionaries to the list, progressively building the dataset.

**5. Function Purpose**
This function acts as a lightweight simulated data source, useful for testing data pipelines, practicing batch processing, and experimenting with transformation logic without relying on external databases.

------
### **Process Data in Batches**

```python
import time

def process_data(data, batch_size):
  for i in range(0, len(data), batch_size):
    yield data[i:i + batch_size]
    time.sleep(2)
```