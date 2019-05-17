OLAP for Big Data on Hadoop
---------------

## Apache Kylin http://kylin.apache.org

Apache Kylin™ is an open source Distributed Analytics Engine designed to provide SQL interface and multi-dimensional analysis (OLAP) on Hadoop/Spark supporting extremely large datasets, original contributed from eBay Inc.

* **ANSI SQL on Hadoop: Kylin supports most ANSI SQL query functions in its ANSI SQL on Hadoop interface.**
* MOLAP cube query serving on billions of rows
* Seamless integration with BI Tools: Kylin currently offers integration with business intelligence tools such as Tableau and third-party applications.
* Open-source ODBC driver: Kylin’s ODBC driver is built from scratch and works very well with Tableau. We have open-sourced the driver to the community as well.

## Druid http://druid.io/

Druid is a new type of database that combines ideas from OLAP/analytic databases, timeseries databases, and search systems to enable new use cases in streaming architectures.

* **Druid supports SQL and can load data from Hadoop, but is not a SQL-on-Hadoop system**
* Columnar storage format
* Indexes for quick filtering. Druid uses CONCISE or Roaring compressed bitmap indexes to create indexes that power fast filtering and searching across multiple columns.
* Massively parallel processing. Druid can process a query in parallel across the entire cluster.
* Realtime or batch ingestion. Druid can ingest data either realtime (ingested data is immediately available for querying) or in batches.
