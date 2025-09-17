This guide covers how to set up and configure a data consumer in the MDS ecosystem to consume Kafka streams through the Eclipse Dataspace Connector (EDC) and the MDS Kafka Client Backend.

### Prerequisites
* MDS Connector or MDS CaaS
* Java 21+
* Docker and Docker Compose
* MDS Kafka Client Backend deployed and running

### Overview
The consumer workflow involves:
1.Catalog Browsing: Discover available datasets
2.Contract Negotiation: Agree on usage terms
3.Transfer Process: Initiate data access
4.EDR Processing: Automatically handle access credentials
5.Data Consumption: Consume Kafka streams via the backend

### Catalog Browsing
Discover available datasets from a data provider: