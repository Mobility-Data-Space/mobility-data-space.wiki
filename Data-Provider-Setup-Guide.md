This guide covers how to set up and configure a data provider in the MDS ecosystem to share Kafka streams through the Eclipse Dataspace Connector (EDC).
### Prerequisites
* Java 21+
* MDS Connector or MDS CaaS
* Docker and Docker Compose
* Access to a Kafka cluster
* OIDC provider
### Asset Creation
Create a Kafka topic asset via the Management API. This defines the data resource that will be shared: