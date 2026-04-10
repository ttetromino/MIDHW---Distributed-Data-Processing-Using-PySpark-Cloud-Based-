# MIDHW---Distributed-Data-Processing-Using-PySpark-Cloud-Based-

### **PART II: BIG DATA PROCESSING**
1. Is the data processed sequentially or distributed?
- Spark processes data through distributed computing.
2. What does Spark do internally?
- Spark distributes data into smaller, independent units called partitions. Each of these partitions is processed concurrently, enabling Spark to execute tasks with greater speed and efficiency.

### **PART III: PERFORMANCE AND SCALABILITY DISCUSSION**

1. How does Spark divide data?
- Spark divides data by dividing them into partitions, where each partition is processed independently and in parallel which allows Spark to run processes efficiently.
2. What happens if dataset size increases?
- If the datasize increases then spark increases the number of data partitions. It can also add nodes in a cluster environment.
3. Why is this better than standard Python processing?
- Python is processed sequentially and is limuted to one cpu. Spark automatically handles paralellism and processess data efficiently.

### **PART IV: CLOUD COMPUTING ANALYSIS**

1. Why is Google Colab considered cloud computing?
- It is counted as cloud computing because it runs on remote servers hosted by Google, providing on-demand computing power by users through the web.
2. Which cloud service model does this resemble (IaaS, PaaS, SaaS)?
- IaaS
3. How does cloud infrastructure help distributed systems?
- It helps distributed systems by allowing elastic resource allocation by using automatic scaling from demand.
