# Kafka

## Commands

Create topic:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic first_topic --create --partitions 3 --replication-factor 1`

List topics:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --list`

Topic properties:

`kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic first_topic --describe`

Kafka console Producer - inserimento messaggi in un topic: 

`kafka-console-producer.sh --broker-list 127.0.0.1:9092 --topic first_topic`

Kakfa console Consumer:

In realtime (lettura stream):

`kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic first_topic`

Tutti i messaggi:

`kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic first_topic --from-beginning`

Consumer con gruppo:

`kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic first_topic --group my-second-application`

Lista dei gruppi:

`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list`

Descrizione property gruppo:

`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-second-application`

Reset offset:

`kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group my-first-application --reset-offsets --to-earliest --execute --topic first_topic`

```
GROUP                          TOPIC                          PARTITION  NEW-OFFSET    
my-first-application           first_topic                    0          0              
my-first-application           first_topic                    1          0              
my-first-application           first_topic                    2          0   
```

Di conseguenza alla partenza di un consumer con il gruppo my-first-application, verranno letti tutti i messaggi dal primo.

Possibilità di spostare l'offset indietro di un determinato numero di messaggi:

```
$ kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group my-first-application --reset-offsets --shift-by 2 --execute --topic first_topic
[2020-05-31 17:04:37,428] WARN New offset (11) is higher than latest offset for topic partition first_topic-0. Value will be set to 9 (kafka.admin.ConsumerGroupCommand$)
[2020-05-31 17:04:37,429] WARN New offset (10) is higher than latest offset for topic partition first_topic-1. Value will be set to 8 (kafka.admin.ConsumerGroupCommand$)
[2020-05-31 17:04:37,429] WARN New offset (9) is higher than latest offset for topic partition first_topic-2. Value will be set to 7 (kafka.admin.ConsumerGroupCommand$)

GROUP                          TOPIC                          PARTITION  NEW-OFFSET     
my-first-application           first_topic                    0          9              
my-first-application           first_topic                    1          8              
my-first-application           first_topic                    2          7    
```

The CLI have many options, but here are the other that are most commonly used:

Producer with keys

```
kafka-console-producer --broker-list 127.0.0.1:9092 --topic first_topic --property parse.key=true --property key.separator=,
> key,value
> another key,another value
```

Consumer with keys

```
kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic first_topic --from-beginning --property print.key=true --property key.separator=,
```   