# Kafka

## Start commends

Stary Zookeeper

`zookeeper-server-start.sh config/zookeeper.properties`

## Commands

Create topic:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic first_topic --create --partitions 3 --replication-factor 1`

List topics:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --list`

Topic properties:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic first_topic --describe`

Inserimento messaggi in un topic: 

`kafka-console-producer.sh --broker-list 127.0.0.1:9092 --topic first_topic`