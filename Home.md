# Disco-Kafka

## Overview
Live detection of outage events using RIPE Atlas disconnection events. Kafka is used for all data processing and storage.

## Architecture Diagram
![](https://github.com/InternetHealthReport/disco-kafka/blob/master/misc/discoKafkaArchitecture.png)

## Running everything 
### live
- Run the producer for probe information frequently (probeDataProducer.py)
- Run forever eventProducer.py (getting the connect/disconnect events)
- Run src/run.py -t 7

### with historical data
- run eventProducer with a specific topic name and the start/end times

- in eventConsumer
    - update the topic name

- change topic for probe archive

- start run with corresponding dates