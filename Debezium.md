# Getting started with Debezium
To be able to install Debezium CDC connector for Kafka you can follow the steps in this page.

## Download Debezium
Check the [Debezium](https://debezium.io/documentation/reference/stable/install.html) download page for the connector that you need to install for your project. If you are following this project/tutorial you want to install the PostgreSQL Debezium connector.

## Configure Postgres

1. Set up the PostgreSQL Database: Enable logical replication in PostgreSQL

```
ALTER SYSTEM SET wal_level = logical;
ALTER SYSTEM SET max_replication_slots = 4;
ALTER SYSTEM SET max_wal_senders = 4;
SELECT pg_reload_conf();
```

2. Create a replication user:
```
CREATE ROLE debezium WITH REPLICATION LOGIN PASSWORD 'dbpassword';
```

3. Create a publication:
```
CREATE PUBLICATION my_publication FOR ALL TABLES;

```
4. Grant REPLICATION Privileges

```
ALTER USER your_postgres_user WITH REPLICATION;
```
5. Open postgresql.conf in a text editor with superuser privileges. For example:
```
sudo nano /etc/postgresql/14/main/postgresql.conf
```
Find the line that sets wal_level. If it’s commented out, uncomment it. If it’s set to replica, change it to logical:
```
wal_level = logical
```
6. Grant Superuser Privileges to the User- Replace your_user with the name of the user you’re using for Debezium:
```
ALTER USER your_user WITH SUPERUSER;
```

## Configure Debezium, Kafka

1. Extract the Connector: Extract the connector into the Kafka plugins directory:
```
mkdir -p kafka/plugins
tar -xvf debezium-connector-postgres-1.9.7.Final-plugin.tar.gz -C kafka/plugins
```

2. Configure Kafka Connect by creating a configuration file named **connect-standalone.properties **under the Kafka config directory with the following content:

```
bootstrap.servers=localhost:9092
key.converter=org.apache.kafka.connect.json.JsonConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
key.converter.schemas.enable=true
value.converter.schemas.enable=true
offset.storage.file.filename=/tmp/connect.offsets
offset.flush.interval.ms=10000
plugin.path=/home/goku/kafka_2.13-3.5.0/plugins
key.converter.schemas.enable=false
value.converter.schemas.enable=false
```

3. Create a **postgresql-connector.properties** file under the Kafka **config** directory with the following content:
```
name=debezium-postgres-connector
connector.class=io.debezium.connector.postgresql.PostgresConnector
tasks.max=1
database.hostname=localhost
database.port=5432
database.user=debezium2
database.password=password
database.dbname=dos
database.server.name=localhost
table.whitelist=dos.public.*
topic.prefix=dos_
plugin.name: pgoutput
transforms=unwrap
transforms.unwrap.type=io.debezium.transforms.ExtractNewRecordState
transforms.unwrap.drop.tombstones=false
```

4. Run Kafka Connect with the Debezium Connector.
Now, you can run Kafka Connect with the Debezium PostgreSQL connector:

```
kafka/bin/connect-standalone.sh kafka/config/connect-standalone.properties kafka/config/postgresql-connector.properties
```

5. Verify Kafka Topics
```
$ kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```
6. Consume messages from Kafka
```
kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic your_postgres_server.public.your_table_name --from-beginning
```