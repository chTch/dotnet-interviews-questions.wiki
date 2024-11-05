
## Questions

### 1. **What is Azure Data Factory (ADF), and how does it work?**

**Answer:**
Azure Data Factory (ADF) is a **cloud-based data integration service** that allows you to create, schedule, and orchestrate **data pipelines**. These pipelines are used to ingest, transform, and move data across various sources and destinations in a secure, scalable, and reliable way.

ADF works through:
- **Pipelines**: Logical grouping of activities that perform data movement and transformation.
- **Activities**: Individual steps like copying data or executing data transformations using Azure services (e.g., Databricks, SQL, Azure Functions).
- **Datasets**: Representations of data from external storage or databases (like Azure Blob Storage, SQL, etc.).
- **Linked Services**: Connections to the data sources and sinks, defining the infrastructure that ADF interacts with.
- **Triggers**: Enable pipelines to run on a schedule or in response to specific events.

---

### 2. **Explain the difference between Azure Data Factory’s Copy Activity and Data Flow Activity.**

**Answer:**
- **Copy Activity**:
  - **Purpose**: It is used to **move data** from a source to a destination (sink) with minimal transformation. It's ideal for simple data copying operations such as ETL or ELT processes where the transformation logic is handled downstream (e.g., by SQL).
  - **Performance**: Optimized for data transfer and can handle **large-scale data movement** efficiently between on-premises and cloud sources.
  
- **Data Flow Activity**:
  - **Purpose**: It allows for more complex, **in-line data transformations**. You can create logic like **joins, aggregations, lookups**, and data cleansing within the ADF pipeline.
  - **Performance**: Leverages **Apache Spark** clusters in the background to perform distributed processing, which makes it suitable for large-scale transformations.
  - **When to Use**: When transformation is needed before loading the data into the target system.

---

### 3. **How do you implement parameterization in Azure Data Factory?**

**Answer:**
Parameterization in ADF enables **dynamic pipelines**, making them reusable across different datasets or environments without hardcoding values.

You can parameterize:
- **Linked services** (e.g., dynamic connection strings).
- **Datasets** (e.g., dynamic file names, paths, or table names).
- **Pipelines** (e.g., dynamic values for activities like Copy or Lookup).

The steps to implement parameterization:
1. **Define parameters** at the pipeline, dataset, or linked service level.
2. Pass these parameters dynamically using the **"Expression Language"** in ADF (using `@parameterName` or `@pipeline().parameters.parameterName`).
3. You can assign values to parameters through **triggers** or **manual input** when executing pipelines.

Example: You can create a parameter for a file name in a dataset and pass different file names based on the execution context, making the pipeline reusable for multiple files.

---

### 4. **What are Integration Runtimes in Azure Data Factory, and what types are available?**

**Answer:**
**Integration Runtimes (IRs)** in ADF are the compute infrastructure used to execute data movement and transformation activities. They provide the connectivity and compute power needed for pipelines. There are three types of IRs:

1. **Azure Integration Runtime**:
   - Fully managed and used for data movement and transformation within **Azure**.
   - No infrastructure setup is required; it's used for activities like copying data between cloud services.

2. **Self-Hosted Integration Runtime**:
   - Used to connect on-premises data stores to Azure Data Factory or to move data between private networks.
   - You install and manage this IR on a VM or physical machine in your environment.
   - It’s ideal for **hybrid scenarios** where on-premises and cloud integration is needed.

3. **Azure-SSIS Integration Runtime**:
   - Allows you to lift and shift **SQL Server Integration Services (SSIS) packages** into Azure.
   - It's used to execute SSIS packages natively within the ADF environment and is typically used when migrating existing ETL workloads.

---

### 5. **How do you handle failures and retries in Azure Data Factory pipelines?**

**Answer:**
Azure Data Factory provides several mechanisms for handling failures and retries in pipelines:

1. **Activity-level retries**:
   - You can configure the **Retry Policy** on each activity (e.g., Copy or Data Flow) in a pipeline.
   - You specify the number of retries and the interval between retries. For example, if a source system is temporarily unavailable, ADF can retry the activity after a delay.

2. **Error Handling with OnFailure/OnCompletion**:
   - ADF supports **conditional execution paths** in pipelines. You can use the **OnFailure** and **OnCompletion** conditions to define alternative actions or clean-up tasks if an activity fails.
   - For example, if a pipeline fails, you can send an alert (via an Azure Function or Logic App) or execute a recovery workflow.

3. **Alerts and Monitoring**:
   - ADF integrates with **Azure Monitor** and **Log Analytics**, where you can set up alerts to notify stakeholders if a pipeline fails.
   - You can also configure triggers that execute pipelines based on error conditions or failures from previous runs.

4. **Failure scenarios**:
   - For example, if a Copy Activity fails due to a timeout or network error, ADF can automatically retry the activity based on the retry policy.
   - If retries are exhausted, you can have a fallback mechanism, like moving the failed files to a **quarantine folder** for manual review.

---

These questions cover **key concepts** in ADF, from **pipeline structure** and **data movement** to **error handling** and **dynamic configurations**, providing a strong technical foundation for assessing a senior developer's understanding of the service.