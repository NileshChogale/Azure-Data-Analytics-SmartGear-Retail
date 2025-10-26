During Week 1 building SmartGear’s analytics slice I was very surprised by how many inbuilt Azure services work together — from Data Lake Storage, blob storage to Databricks, Synapse, and Data Factory — letting small teams move from raw files to useful insights quickly without building everything from scratch.

A challenge I hit was permissions and connectivity: tools would sometimes fail to read storage due to access settings.

I’d choose Data Factory when the task is orchestration, scheduled file movement, or simple format copies (repeatable ETL flows). I’d choose Databricks notebooks when you need custom transformations, exploratory analysis, or heavy data processing with Spark. For SmartGear’s Week 1 work, the combination (ADF for nightly ingest, Databricks for aggregation) provided the best balance of automation and analytics agility.
