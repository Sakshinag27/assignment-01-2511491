## Storage Systems

To achieve the objectives of the hospital system, a combination of different storage technologies is adopted, where each component serves a distinct role.
A Data Lake (for example, S3 or GCS) is used as the central repository for all types of raw data. This includes structured data like transaction records, semi-structured data such as logs, and unstructured data like patient notes. The data lake is ideal for handling large-scale healthcare data due to its flexibility and ability to store data in its original form.
For analytical and reporting needs, a Data Warehouse is used. It stores refined and well-structured data, enabling fast and efficient queries. This helps generate insights such as hospital occupancy rates and departmental cost analysis. To manage real-time ICU monitoring data, streaming tools like Kafka or Kinesis are utilized, which continuously collect and process incoming data before forwarding it to storage systems.
Additionally, a Vector Database is implemented to handle embeddings of patient-related information. This allows doctors to perform intelligent searches using natural language, making it easier to find relevant medical records based on meaning rather than exact keywords. On top of this, machine learning models make use of the processed data from both the warehouse and the lake to predict outcomes like the likelihood of patient readmission.

---

## OLTP vs OLAP Boundary

The OLTP layer includes core operational systems such as the hospital’s EHR, billing platforms, and ICU monitoring devices. These systems are responsible for capturing and managing real-time transactional data, including patient record updates, billing transactions, and continuous vital sign readings. Their primary focus is speed, accuracy, and handling day-to-day operations efficiently.
On the other hand, the OLAP layer starts from the data ingestion stage, where information is collected from OLTP systems and stored in the data lake. This data is then processed, transformed, and moved into analytical platforms such as the data warehouse and vector database. Unlike OLTP, these systems are designed for deeper analysis, reporting, and machine learning use cases rather than real-time transactions.
Maintaining this separation between OLTP and OLAP is essential, as it prevents heavy analytical workloads from impacting operational systems. This ensures that critical hospital applications remain fast, reliable, and continuously available.

---

## Trade-offs

A key challenge in this architecture is the added complexity that comes from integrating multiple components such as the data lake, data warehouse, vector database, streaming systems, and machine learning models. Coordinating these different layers increases system management effort, operational costs, and requires skilled expertise to maintain smooth functioning.
To address this challenge, adopting a more unified approach like a data lakehouse can help reduce fragmentation across systems. In addition, leveraging managed cloud services (for example, AWS or GCP offerings) can offload much of the infrastructure burden and simplify deployment and maintenance. The use of orchestration and monitoring tools further helps in ensuring reliable data pipelines and consistent system performance.
Although the architecture introduces complexity, it offers significant advantages such as scalability, adaptability, and support for both real-time and batch processing. These benefits make it a strong fit for modern, AI-driven healthcare systems that require both performance and flexibility.