To access the Mobility Data Space in a convenient way you have to install and configure the MDS version of the Eclipse Data Connector.

We strongly recommend that you use docker-images and start the deployment via docker-compose.

_Expected audience of this tutorial: We assume, the reader of this tutorial to be familiar with software development and software deployment in corporate infrastructures. Thus, no introduction is given to setup the basics like Java, Docker, etc. Please also note to secure the Dataspace Connector and MDS Dataspace Connector UI (change passwords, use reverse proxy, etc.)_


# MDS Test environment
## Docker approach
1. Copy all files from deployment example repository folder https://github.com/Mobility-Data-Space/Deployment-Examples/tree/main/docker-test-environment 
   * docker-compose.yml
   * conf/config.json
   * conf/keystore_ids.p12
   * conf/keystore_tls.p12
   * conf/truststore.p12

Clearing House and DAPS environment variables are pointing to the test environment:
  ```
    CLEARING_HOUSE_URL=https://clearing.test.mobility-dataspace.eu
    DAPS_URL=https://daps.test.mobility-dataspace.eu
    DAPS_TOKEN_URL=https://daps.test.mobility-dataspace.eu/token
    DAPS_KEY_URL=https://daps.test.mobility-dataspace.eu/jwks.json
    DAPS_INCOMING_DAT_DEFAULT_WELLKNOWN=/jwks.json
    DAPS_WHITELISTED_URL=https://daps.test.mobility-dataspace.eu
  ```
2. Adjust `docker-compose.yml` to your needs:
   * If run in an infrastructure with a reverse proxy, you might want to disable `SERVER_SSL_ENABLED` as your reverse proxy most probably will terminate TLS. Otherwise, you need to mount your x509 certificate for TLS connections to the `keystore_tls.p12` file.
   * Replace default passwords (`SPRING_SECURITY_USER_NAME` and `SPRING_SECURITY_USER_PASSWORD` as well as `CONNECTOR_USER` and `CONNECTOR_PASSWORD`).
   
   _Further information about how to configure Dataspace Connector can be found [here](https://international-data-spaces-association.github.io/DataspaceConnector/Deployment/Configuration) and [here](https://github.com/International-Data-Spaces-Association/IDS-Messaging-Services/wiki/09.-Settings:-Connector-Configuration)._  
   Be aware that `application.properties` variable names must be camel cased for docker (see [Spring Boot Docs](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config)).