Save `/tmp/payload` as

```json
{
  "name": "inventory-connector",  
  "config": {  
    "connector.class": "io.debezium.connector.mysql.MySqlConnector",
    "tasks.max": "1",  
    "database.hostname": "mysql",  
    "database.port": "3306",
    "database.user": "debezium",
    "database.password": "dbz",
    "database.server.id": "1",  
    "database.server.name": "dbserver1",  
    "database.include.list": "inventory",  
    "database.allowPublicKeyRetrieval":"true",
    "database.history.kafka.bootstrap.servers": "kafka:9092",  
    "database.history.kafka.topic": "schema-changes.inventory",
    "database.serverTimezone": "Europe/Rome",
    "tombstones.on.delete": "false"
  }
}
```

then load it via

```
curl -X POST -H "Accept: application/json" -H "Content-Type: application/json" -d@/tmp/payload http://localhost:8083/connectors/
```