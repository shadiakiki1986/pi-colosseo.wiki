Notes on backend to hold the data
- postgresql
  - can handle 1TB
    - https://www.postgresql-archive.org/Bulk-Insert-into-PostgreSQL-td6026942.html
  - use pandas to load csv file(s) in chunks and import into pg
    - https://pythondata.com/working-large-csv-files-python/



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


Create index
```
CREATE INDEX ON resource_usage8 USING btree (mtr_resourceid, mtr_metrictype, mtr_timestamp);
```

got error
```
ERROR:  could not extend file "base/16384/16543.61": wrote only 4096 of 8192 bytes at block 7998166
HINT:  Check free disk space.
```

simple queries just hang
```
enel_cloudwatch=# select count(*) from resource_usage8;
```

Change some types
```
enel_cloudwatch=# alter table resource_usage8 alter column mtr_resourceid type varchar(30);
```
