[published at https://gist.github.com/shadiakiki1986/981d8f65e9fdc11f63fb84f0555fba07]

# Steps to restore snapshot

Install opendistro for elasticsearch
https://opendistro.github.io/for-elasticsearch-docs/docs/install/deb/

Install kibana
https://opendistro.github.io/for-elasticsearch-docs/docs/kibana/
and login with defaults admin:admin

Go to Kibana "Dev tools" to run queries below

Test
GET /
Equivalent of curl call:
curl -u admin:admin --insecure -XGET https://localhost:9200


List repositories
GET _cat/repositories
# empty


Copy file from s3
mkdir es_bkp/es_enel -p
aws s3 sync "s3://..." es_bkp/es_enel
sudo chmod 777 es_bkp -R


Add repository
curl -u admin:admin --insecure  -H 'Content-Type: application/json' -XPUT \
  https://localhost:9200/_snapshot/fs_enel \
  -d '{
  "type": "fs",
  "settings": {
    "location": "es_enel",
    "compress": true
  }
}'


Check admin role
curl -u admin:admin --insecure -XGET https://localhost:9200/_security/role/admin
# doesn't work

# check admin access rights
curl -u admin:admin --insecure -XGET https://localhost:9200/_shield/authenticate


List snapshots in repo
curl -u admin:admin --insecure  -XGET https://localhost:9200/_cat/repositories
# fs_enel


List all snapshots in repository
GET /_snapshot/fs_enel/_all
{
  "snapshots" : [ ]
}


Restore from snapshot
POST _snapshot/fs_enel/snapshot_1/_restore?wait_for_completion=true
