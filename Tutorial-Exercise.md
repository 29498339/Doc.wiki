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
Hive adn Impala also allow you to create tables by defining a schema over existing files with 'CREATE EXTERAL TABLE'statements, similar to traditional relational databases. But Sqoop already created these tables for us, so we can go ahead and query them.<br>
We're going to use Hue's Impala app to query our tables. Hue provides a web-based interface for many of the tools in CDH and can be found on port 8888 of your Manager Node. In the QuickStartVM, the administrator username for Hue is 'cloudera' and the password is 'cloudera'.<br>
To save time during queries, Impala does not poll constantly for metadata changes. So the first thing we must do is tell Impala that its metadata is out of date. Then we should see our tables show up, ready to be queried:<br>
invalidate metadata;<br>
show tables;<br>
You can also click on the "Refresh Table List" icon on the left to see your new tables in the side menu.<br>
Now that your transaction data is readily available for structured queries in CDH, it's tiem to address DataCo's business question.<br>
You may notice that we told Sqoop to import the data into Hive but used Impala to query the data. This is because Hive and Impala can share both data files and the table metadata. Hive works by compiling SQL queries into MapReduce jobs, which makes it very flexible, whereas Impala executes queries itself and is built from the ground up to be as fast as possible, which makes it better for interactive analysis. We'll use Hive later for an ETL workload.<br>




