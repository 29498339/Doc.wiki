## 1. Define a Business Question <br>
## 2. Ingest and Query Relational Data <br>
To analyze the transaction data in the new platform, we need to ingest it into the Hadoop Distributed File System (HDFS). We need to find a tool that easily transfers structured data from a RDBMS to HDFS, while preserving structure. That enables us to query the data, but not interfere with or break any regular workload on it.<br>
Apache Sqoop, which is part of CDH, is that tool. The nice thing about Sqoop is that we can automactically load our relational data from MySQL into HDFS, while preserving the structure.<br>
You should first open a terminal, which you can do by clicking the black "Terminal" icon at the top of your screen. Once it is open, you can launch the Sqoop job:<br>
$ sqoop import-all-tables -m1 --connect jdbc:mysql://quickstart:3306/retail_db --username=retail_dba --password=cloudera --compression-codec=snappy --as-parquetfile --warehouse-dir=/user/hive/warehouse --hive-import <br>
This command may take a while to complete, but it is doing a lot. It is launching MapReduce jobs to pull the data from our MySQL database and write the data to HDFS, distributed across the cluster in Apache Parquet format. It is also creating tables to represent the HDFS files in Impala/Apache Hive with matching schema.<br>
Parquet is a format designed for analytical applications on Hadoop. Instead of grouping your data into rows like typcial data formats, it groups your data into columns. This is ideal for many analytical queries where instead of retriveing data from specific records, you're analyzing relationships between specific variables across many records. Parquet is desgined to optimize data storage and retriveval in these scenarios.<br>
Once the command is complete we can confirm that our data was imported into HDFS:<br>
$ hadoop fs -ls /user/hive/warehouse/ <br>
$ hadoop fs -ls /user/hive/warehouse/categories/ <br>




