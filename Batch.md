# Ingesting data in batch mode

**Batch ingestion** is a data processing technique whereby large volumes of data are collected, processed, and loaded into a system at scheduled intervals, rather than in real-time. This approach allows organizations to handle substantial amounts of data efficiently by grouping data into batches, which are then processed collectively. For example, a company might collect customer transaction data throughout the day and then process it in a single batch during off-peak hours. This method is particularly useful for organizations that need to process high volumes of data but do not require immediate analysis.

### Advantages and disadvantages
Batch ingestion offers several notable advantages that make it an attractive choice for many data processing needs:

- **Efficiency** is a key benefit, as batch processing allows for the handling of large volumes of data in a single operation, optimizing resource usage and minimizing overhead
- **Cost-effectiveness** is another benefit, reducing the need for continuous processing resources and lowering operational expenses.
- **Simplicity** makes it easier to manage and implement periodic data processing tasks compared to real-time ingestion, which often requires more complex infrastructure and management
- **Robustness**, as batch processing is well-suited for performing complex data transformations and comprehensive data validation, ensuring high-quality, reliable data

However, batch ingestion also comes with certain drawbacks:

- There is an inherent delay between the generation of data and its availability for analysis, which can be a critical issue for applications requiring real-time insights.
- Resource spikes can occur during batch processing windows, leading to high resource usage and potential performance bottlenecks
- Scalability can also be a concern, as handling very large datasets may require significant infrastructure investment and management
- Lastly, maintenance is a crucial aspect of batch ingestion; it demands careful scheduling and ongoing maintenance to ensure the timely and reliable execution of batch jobs