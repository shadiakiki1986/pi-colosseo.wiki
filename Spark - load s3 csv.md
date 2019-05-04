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


postgresql attempt 1 with pandas .. TOO SLOW compared to COPY below
- install pg
  - apt-get install postgresql
- create db and user
  - https://www.cyberciti.biz/faq/howto-add-postgresql-user-account/
  - CREATE USER shadi WITH PASSWORD '...';
  - GRANT ...
  - ...


postgresql COPY from CSV

```
CREATE TABLE resource_usage7 AS SELECT * FROM resource_usage6 WHERE 1=2;   
alter table resource_usage7 drop column index;
ALTER TABLE resource_usage7 ALTER COLUMN mtr_project DROP NOT NULL;
ALTER TABLE resource_usage7 ALTER COLUMN mtr_project TYPE text;
alter table resource_usage7 drop column resourcetype;
alter table resource_usage7 drop column fn;
COPY resource_usage7 FROM '/home/ubuntu/environment/pi_cloudwatch_instances_2019_01_split/pi_cloudwatch_instances_2019_01_full.i.00001.csv';
COPY resource_usage7 FROM '/home/ubuntu/environment/pi_cloudwatch_instances_2019_01_split/pi_cloudwatch_instances_2019_01_full.i.00001.csv' (header true, format csv);
...

CREATE TABLE resource_usage8 AS SELECT * FROM resource_usage7 WHERE 1=2;   
GRANT ALL PRIVILEGES ON TABLE resource_usage8 TO shadi;
bash pg_copy_enel_csv.sh

```


```
enel_cloudwatch=# \d resource_usage7
                        Table "public.resource_usage7"
     Column     |            Type             | Collation | Nullable | Default
----------------+-----------------------------+-----------+----------+---------
 mtr_resourceid | text                        |           |          |
 mtr_project    | double precision            |           |          |
 mtr_timestamp  | timestamp without time zone |           |          |
 mtr_metrictype | text                        |           |          |
 mtr_max        | double precision            |           |          |
 mtr_sum        | double precision            |           |          |
 mtr_average    | double precision            |           |          |
 resourcetype   | text                        |           |          |
 fn             | text                        |           |          |
```

Perhaps it was possible to directly copy the original 100GB zip file ... but it's difficult to track it
