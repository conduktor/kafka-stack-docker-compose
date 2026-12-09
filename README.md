# kafka-stack-docker-compose

[![CI](https://github.com/conduktor/kafka-stack-docker-compose/actions/workflows/main.yml/badge.svg)](https://github.com/conduktor/kafka-stack-docker-compose/actions/workflows/main.yml)

Docker Compose files to run Kafka on your machine: one broker or three, KRaft or ZooKeeper, with or without Schema Registry, Kafka Connect, ksqlDB and [Conduktor Console](https://www.conduktor.io/get-started). The listeners are already set up so clients can reach the brokers from your host, from other containers, and from inside the Compose network.

An open-source project by [Conduktor](https://www.conduktor.io/), the Kafka operations platform.

![Conduktor](https://raw.githubusercontent.com/conduktor/conduktor.io-public/refs/heads/main/logo/logo-signature.png)

## Quick start

You need Docker with Compose v2 (`docker compose`, not the old `docker-compose`). Linux, macOS (Intel and Apple silicon) and Windows all work.

```sh
git clone https://github.com/conduktor/kafka-stack-docker-compose.git
cd kafka-stack-docker-compose
docker compose -f conduktor-kafka-single.yml up -d
```

Kafka answers on `localhost:9092` and Console on [localhost:8080](http://localhost:8080). On your first visit, Console asks you to create an admin account.

Stop with `docker compose -f conduktor-kafka-single.yml down`. Add `-v` to delete the data as well.

## Pick a stack

| File | Metadata | Brokers | Also runs |
|---|---|---|---|
| `conduktor-kafka-single.yml` | KRaft | 1 | Conduktor Console |
| `kraft-kafka-multiple.yml` | KRaft | 3 | |
| `full-stack.yml` | ZooKeeper | 1 | Schema Registry, REST Proxy, Kafka Connect, ksqlDB, Conduktor Console |
| `zk-single-kafka-single.yml` | ZooKeeper | 1 | |
| `zk-single-kafka-multiple.yml` | ZooKeeper | 3 | |
| `zk-multiple-kafka-single.yml` | 3 ZooKeeper nodes | 1 | |
| `zk-multiple-kafka-multiple.yml` | 3 ZooKeeper nodes | 3 | |
| `zk-multiple-kafka-multiple-schema-registry.yml` | 3 ZooKeeper nodes | 3 | Schema Registry |

Every file starts with `docker compose -f <file> up -d` and stops with `docker compose -f <file> down`.

The KRaft files run Confluent Platform 8.4. Kafka 4.0 removed ZooKeeper, so the ZooKeeper files stay on Confluent Platform 7.9, the last release line that supports it. Use them to reproduce an existing ZooKeeper setup. For anything else, start with a KRaft file.

The three-broker files are the ones to use for replication and failover: stop a broker with `docker stop kafka2` and partition leadership moves to the other two.

## Connecting to Kafka

Each broker has three listeners, one per place your client can run:

| Broker | From your host | From a container outside this stack | From a service in this stack |
|---|---|---|---|
| `kafka1` | `localhost:9092` | `host.docker.internal:29092` | `kafka1:19092` |
| `kafka2` | `localhost:9093` | `host.docker.internal:29093` | `kafka2:19093` |
| `kafka3` | `localhost:9094` | `host.docker.internal:29094` | `kafka3:19094` |

`host.docker.internal` resolves out of the box with Docker Desktop on macOS and Windows. On Linux, start the client container with `--add-host=host.docker.internal:host-gateway`, or add `extra_hosts: ["host.docker.internal:host-gateway"]` to its Compose service.

The other services, from your host:

| Service | Address | Files |
|---|---|---|
| Conduktor Console | [localhost:8080](http://localhost:8080) | `conduktor-kafka-single.yml`, `full-stack.yml` |
| Schema Registry | `localhost:8081` | `full-stack.yml`, `zk-multiple-kafka-multiple-schema-registry.yml` |
| REST Proxy | `localhost:8082` | `full-stack.yml` |
| Kafka Connect | `localhost:8083` | `full-stack.yml` |
| ksqlDB | `localhost:8088` | `full-stack.yml` |
| ZooKeeper | `localhost:2181`, plus `2182` and `2183` with three nodes | ZooKeeper files |
| JMX on `kafka1` | `localhost:9999` | `conduktor-kafka-single.yml`, `full-stack.yml`, `zk-single-kafka-single.yml`, `zk-multiple-kafka-single.yml` |

### Exposing Kafka to other machines

Brokers advertise `127.0.0.1` by default, so only clients on your machine can follow the address they hand out. To let other machines connect, set `DOCKER_HOST_IP` to your machine's IP when you start the stack:

```sh
DOCKER_HOST_IP=192.168.1.20 docker compose -f conduktor-kafka-single.yml up -d
```

These brokers have no authentication and no encryption, and Docker publishes their ports on every network interface. Only do this on a network you trust.

## Conduktor Console

Console comes with `conduktor-kafka-single.yml` and `full-stack.yml`, already connected to the cluster. In `full-stack.yml` it also knows about Schema Registry and Kafka Connect.

On the first visit it asks you to create an admin account. To skip that step, add `CDK_ADMIN_EMAIL` and `CDK_ADMIN_PASSWORD` to the `conduktor-console` environment, in `conduktor-kafka-single.yml` or in `conduktor.yml` (which `full-stack.yml` reuses).

To serve it on another port, change only the host side of the mapping, since Console always listens on `8080` inside its container. For example, for port `8090`:

```yaml
  conduktor-console:
    ports:
      - "8090:8080"
```

## Kafka Connect

`full-stack.yml` installs two connectors when Kafka Connect starts: Debezium MySQL and the Datagen connector. There are two ways to add your own:

- Put the connector's JAR files in a `connectors` directory next to the Compose file, for example `connectors/my-connector/my.jar`. It is mounted into the container as a plugin path.
- Add a line to the `kafka-connect` startup command in `full-stack.yml`, next to the existing ones:

```sh
confluent-hub install --no-prompt debezium/debezium-connector-postgresql:latest
```

## Data

`docker compose -f <file> down -v` removes the containers and their volumes, so the next `up` starts from scratch.

Without `-v`, the Conduktor Console and PostgreSQL named volumes survive and the next `up` reuses them. Kafka and ZooKeeper start empty after a plain `down` anyway, but their old data stays on disk in anonymous volumes until you run `docker volume prune`.

`docker compose stop` and `docker compose start` keep everything, with no volume configuration needed.

To keep Kafka data across `down` and `up`, mount named volumes on the data directories. With ZooKeeper, persist ZooKeeper too, otherwise Kafka fails to start on the next `up`. In `zk-single-kafka-single.yml` (only the relevant lines):

```yaml
  zoo1:
    volumes:
      - zoo1_data:/var/lib/zookeeper/data
      - zoo1_log:/var/lib/zookeeper/log

  kafka1:
    volumes:
      - kafka1_data:/var/lib/kafka/data

volumes:
  zoo1_data: {}
  zoo1_log: {}
  kafka1_data: {}
```

In the KRaft files, one volume on `/var/lib/kafka/data` per broker is enough, since it also holds the cluster metadata.

## Configuration recipes

All snippets show only the lines to add or change.

### Change a Kafka port

The host port and the advertised `EXTERNAL` port must match. To move `kafka1` from `9092` to `12345` in a ZooKeeper file:

```yaml
  kafka1:
    ports:
      - "12345:12345"
    environment:
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka1:19092,EXTERNAL://${DOCKER_HOST_IP:-127.0.0.1}:12345,DOCKER://host.docker.internal:29092
```

The KRaft files declare `KAFKA_LISTENERS` explicitly, so change `EXTERNAL` there as well:

```yaml
      KAFKA_LISTENERS: INTERNAL://0.0.0.0:19092,EXTERNAL://0.0.0.0:12345,DOCKER://0.0.0.0:29092,CONTROLLER://0.0.0.0:9099
```

### Change a ZooKeeper port

To move `zoo1` to `12181`:

```yaml
  zoo1:
    ports:
      - "12181:12181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 12181

  kafka1:
    environment:
      KAFKA_ZOOKEEPER_CONNECT: "zoo1:12181"
```

### Quieter broker logs

```yaml
  kafka1:
    environment:
      KAFKA_LOG4J_ROOT_LOGLEVEL: WARN
      KAFKA_LOG4J_LOGGERS: "kafka.controller=WARN,state.change.logger=WARN"
```

Both variables work with the Confluent Platform 7.9 and 8.4 images.

### Use less disk

For local testing only: 16 MB segments and at most 128 MB kept per partition.

```yaml
  kafka1:
    environment:
      KAFKA_LOG_SEGMENT_BYTES: 16777216
      KAFKA_LOG_RETENTION_BYTES: 134217728
```

## Going further

- Kafka Connect connectors: [awesome-kafka-connect](https://github.com/conduktor/awesome-kafka-connect)
- Kafka resources, tools and libraries: [awesome-kafka](https://github.com/conduktor/awesome-kafka)
