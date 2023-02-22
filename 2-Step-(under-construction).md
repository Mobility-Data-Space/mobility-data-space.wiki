To access the Mobility Data Space in a convenient way you have to install and configure the Dataspace Connector and the MDS Dataspace Connector UI.

Generally, two ways exist, to get the connector and its UI up and running: Either you download the source code and run it locally or you use docker-images and start everything via docker-compose. We recommend using docker-compose!

_Expected audience of this tutorial: We assume, the reader of this tutorial to be familiar with software development and software deployment in corporate infrastructures. Thus, no introduction is given to setup the basics like Java, Docker, etc. Please also note to secure the Dataspace Connector and MDS Dataspace Connector UI (change passwords, use reverse proxy, etc.)_ 

# MDS Test environment

1. Clone or download the [repository with MDS edc extensions](https://github.com/sovity/edc-extensions). Open the `docker-compose.yaml` file.

Clearing House, Broker and DAPS environment variables are pointing to the test environment:
  ```
    EDC_BROKER_BASE_URL: https://broker.test.mobility-dataspace.eu/
    EDC_CLEARINGHOUSE_LOG_URL: https://clearing.test.mobility-dataspace.eu/messages/log
    EDC_OAUTH_TOKEN_URL: https://daps.test.mobility-dataspace.eu/token
    EDC_OAUTH_PROVIDER_JWKS_URL: https://daps.test.mobility-dataspace.eu/jwks.json
  ```
2. Customize `docker-compose.yaml` to your needs.
   * set the name of the connector as `EDC_CONNECTOR_NAME`
   * set the description of the connector as `EDC_IDS_DESCRIPTION`
   * set the domain of the connector as `EDC_HOSTNAME`. Please be aware, that this attribute matches with the domain in [your sertificate](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/1.-Step-(Connector-Certificate)#mds-test-environment)  
   * set the curator of the connector (i.e. the company, which owns data offerings) as URL as `EDC_IDS_CURATOR` 
   * if needed set the maintainer (i.e. the company, which publishes data offerings) of the connector as URL as `EDC_IDS_MAINTAINER`

3. Configure the certificate. For this you need a jks certificate and a SKI:AKI combination
   * Make sure you're on Linux or on a bash console (e.g. WSL or Git Bash) and have openssl and keytool installed
   * Navigate in the console to the resources/docs directory
   * Run the script `./get_client.sh [filepath].p12 [password]` and substitute [filepath] to the p12 certificate filepath and [password] to the certificate password (default: password)
   *  The jks file will be generated in the same folder as your p12 file and the SKI/AKI combination is printed out in the console. 
   *  Copy the SKI:AKI combination to the variable `EDC_OAUTH_CLIENT_ID` (optionally also save it to your password manager)
   *  Check that the jks file is in the folder defined in the variable `EDC_KEYSTORE` (default: `resources/vault/edc/`) The path and keystore name can be changed if needed.

4. Start the docker.
   *  Login into GitHub Container Registry (GHCR): `$ docker login ghcr.io` You can also login using [a GitHub token](https://github.com/settings/tokens): `echo [token] | docker login ghcr.io -u [username] --password-stdin ` 
   *  Start via `$ docker compose up` in the docker-compose file folder

![1](https://user-images.githubusercontent.com/91048868/220661900-2f3b5023-c2e7-45db-b7e5-a057db9c9725.jpg)

Congratulations! You are now running the MDS vesrion of the EDC connector.

## Further information