# Disco-Kafka

## Overview
Live detection of outage events using RIPE Atlas disconnection events. Kafka is used for all data processing and storage.

## Architecture Diagram
![](https://github.com/InternetHealthReport/disco-kafka/blob/master/misc/discoKafkaArchitecture.png)

## Running everything
Run the producer for probe information frequently (probeDataProducer.py)
Run forever eventProducer.py (getting the connect/disconnect events)
Run src/run.py -t 7

