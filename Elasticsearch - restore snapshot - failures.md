Moved section of restoring elasticsearch snapshot to
https://gist.github.com/shadiakiki1986/981d8f65e9fdc11f63fb84f0555fba07

----------------------------
Below are the things that are irrelevant
----------------------------



Instructions to load elasticsearch snapshot

- Launch new Cloud9 IDE
- install elasticsearch from terminal
  - https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html
- install s3 repository plugin
  - https://www.elastic.co/guide/en/elasticsearch/plugins/current/repository-s3.html
  - cd /usr/share/elasticsearch && sudo bin/elasticsearch-plugin install repository-s3
- modify `/etc/elasticsearch/jvm.options` to allow insecure credentials
  - https://stackoverflow.com/a/49363336/4126114
- restart elasticsearch
  - sudo service elasticsearch restart
- install cerebro
  - https://github.com/lmenezes/cerebro
  - sudo service apache2 stop
  - sudo bin/cerebro -Dhttp.port=80 -Dhttp.address=127.0.0.1

- create s3 repo

```
PUT _snapshot/elasticsearch_snapshots
{
  "type": "s3",
  "settings": {
    "bucket": "enel-aws",
    "base_path": "elasticsearch_snapshots",
    "region": "eu-central-1",
    "access_key": "AKIAZ72JV45RNPX4SS24",
    "secret_key": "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"
  }
}
```

- create fs repo

```
PUT _snapshot/fs_enel
{
  "type": "fs",
  "settings": {
    "location": "/home/ubuntu/environment/es_enel2",
    "compress": true
  }
}
```

- upload existing snapshot files to s3
- list snapshots

```
GET
_cat/snapshots/fs_enel?v
```

- create restore

```
POST
_snapshot/fs_enel/snapshot/_restore?wait_for_completion=true
```


Loading google drive in ubuntu
- followed https://github.com/astrada/google-drive-ocamlfuse/wiki/Headless-Usage-%26-Authorization
- 321315792727-neimqfo2eoao0j96e2977uhb5qtf700l.apps.googleusercontent.com
- _B_oLBtcZAiltrLOsUrxe4uH



Added
path.repo: ["/home/ubuntu/environment/es_bkp/"]
to
"/etc/elasticsearch/elasticsearch.yml"
as per
https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-snapshots.html#_shared_file_system_repository
from
https://discuss.elastic.co/t/path-repo-is-empty/25166/3



###########################


OTHER

Optional: In kibana, change password of kibanaro to kibanaro

List snapshots in repository
curl -u admin:admin --insecure  -XGET https://localhost:9200/_cat/repositories/fs_enel
{
  "error": {
    "root_cause":[
    {"type":"security_exception",
    "reason":"Unexpected exception indices:data/read/get"}
    ],
    "type":"security_exception",
    "reason":"Unexpected exception indices:data/read/get"
  },
  "status":500
}


Create new role (otherwise restore with admin fails)
curl -u admin:admin --insecure  -H 'Content-Type: application/json' -XPOST \
  https://localhost:9200/_security/role/admin \
  -d '{
  ...
}'


Check admin role
```
curl -u admin:admin --insecure -XGET https://localhost:9200/_security/role/admin
# doesn't work
