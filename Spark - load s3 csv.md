- Install spark on ec2 cloud9, [ref](https://spark.apache.org/docs/latest/quick-start.html)
- I already had java (maybe from elasticsearch)
- follow more steps from references
  - list
    - https://opensource.com/article/18/11/pyspark-jupyter-notebook
    - https://idroot.us/linux/install-apache-spark-ubuntu-18-04-lts/
  - when downloading spark in ec2, use a US mirror
    - eg http://mirror.cogentco.com/pub/apache/spark/spark-2.4.2/spark-2.4.2-bin-hadoop2.7.tgz
  - pip3 install pyspark


Notes on backend to hold the data
- postgresql
  - can handle 1TB
    - https://www.postgresql-archive.org/Bulk-Insert-into-PostgreSQL-td6026942.html
  - use pandas to load csv file(s) in chunks and import into pg
    - https://pythondata.com/working-large-csv-files-python/

- apache hive
  - https://cwiki.apache.org/confluence/display/Hive/GettingStarted#GettingStarted-RunningHive
  - will be fun to learn


postgresql attempt
- install pg
  - apt-get install postgresql
- create db and user
  - https://www.cyberciti.biz/faq/howto-add-postgresql-user-account/
  - CREATE USER shadi WITH PASSWORD '...';
  - ...
