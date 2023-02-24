To access the Mobility Data Space in a convenient way you have to install and configure the MDS Version of the Eclipse Dataspace Connector.

We strongly recommend that you use docker-images and start the connector deployment via docker-compose.

_Expected audience of this tutorial: We assume, the reader of this tutorial to be familiar with software development and software deployment in corporate infrastructures. Thus, no introduction is given to setup the basics like Java, Docker, etc. Please also note to secure the Connector (change default passwords etc.)_ 

# MDS Test environment

1. Clone or download the [repository with the MDS EDC version](https://github.com/sovity/edc-extensions). Open the `docker-compose.yaml` file.

Clearing House, Broker and DAPS environment variables are pointing to the test environment:
  ```
    EDC_BROKER_BASE_URL: https://broker.test.mobility-dataspace.eu/
    EDC_CLEARINGHOUSE_LOG_URL: https://clearing.test.mobility-dataspace.eu/messages/log
    EDC_OAUTH_TOKEN_URL: https://daps.test.mobility-dataspace.eu/token
    EDC_OAUTH_PROVIDER_JWKS_URL: https://daps.test.mobility-dataspace.eu/jwks.json
  ```
2. Customize [docker-compose.yaml](https://github.com/sovity/edc-extensions/blob/main/docker-compose.yaml) to your needs as described in the repository's [README.md](https://github.com/sovity/edc-extensions/blob/main/README.md). As an excerpt:
   * set the name and title of the connector to your needs (`EDC_IDS_TITLE` and `EDC_CONNECTOR_NAME`)
   * set the description of the connector via `EDC_IDS_DESCRIPTION`
   * set the domain of the connector as `EDC_HOSTNAME`. Please be aware, that this attribute is aligned with the domain in [your certificate](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/1.-Step-(Connector-Certificate)#mds-test-environment)  
   * set the curator of the connector (i.e. the company, which owns data offerings) as URL via `EDC_IDS_CURATOR`

3. Use your certificate. For this you need a jks certificate and a SKI:AKI combination
   * Make sure you're on Linux or on a bash console (e.g. WSL or Git Bash) and have openssl and keytool installed
   * Navigate in the console to the resources/docs directory
   * Run the script `./get_client.sh [filepath].p12 [password]` and substitute [filepath] to the p12 certificate filepath and [password] to the certificate password (default: password). Please be aware that you are using the p12 certificate issued for the MDS **test** environment.
   *  The jks file will be generated in the same folder as your p12 file and the SKI/AKI combination is printed out in the console. 
   *  Copy the SKI:AKI combination to the variable `EDC_OAUTH_CLIENT_ID` in the `docker-compose.yaml`
   *  Move the generated jks keystore file into the folder `resources/vault/edc/` and adjust variable `EDC_KEYSTORE` in docker-compose to use the correct file name of your copied jks file.

4. Start EDC via docker.
   *  Login into GitHub Container Registry (GHCR): `$ docker login ghcr.io` You can also login using [a GitHub token](https://github.com/settings/tokens): `echo [token] | docker login ghcr.io -u [username] --password-stdin ` 
   *  Start via `$ docker compose up` in the docker-compose file folder
   *  Open the MDS EDC Frontend (in case of a local deployment by default under http://localhost:11000/dashboard)

![1](https://user-images.githubusercontent.com/91048868/220661900-2f3b5023-c2e7-45db-b7e5-a057db9c9725.jpg)

Congratulations! You are now running the MDS version of the EDC connector. Please check the [MDS Test Environment Broker](https://catalog.test.mobility-dataspace.eu/connector). Your connector shall be visible at the broker.

## Further information

### Why can't I just use [EDC Connector](https://github.com/eclipse-edc/Connector)?

Unfortunately the Eclipse Dataspace Components Connector is not compatible with MDS central components, i.e. Broker and Clearing House. Therefore, we developed extensions which allow an interaction between the EDC and the MDS Broker or the MDS Clearing House. Additionally, the MDS EDC Frontend provides several enhancements, necessary for MDS interaction (it is also part docker-compose package). 

### What should the variable EDC_OAUTH_CLIENT_ID look like?

`EDC_OAUTH_CLIENT_ID: 7X:7Y:...:B2:94:keyid:6A:2B:...:28:80`

### Which meta information attributes can be sent to the MDS Broker?
  ```
- id: "asset:prop:id"
- name: "asset:prop:name"
- contentType: "asset:prop:contenttype"
- description: "asset:prop:description"
- version: "asset:prop:version"
- keywords: "asset:prop:keywords"
- language: 'asset:prop:language'
- publisher: "asset:prop:publisher"
- standardLicense: "asset:prop:standardLicense"
- endpointDocumentation: "asset:prop:endpointDocumentation"

MDS-specific attributes:
- dataCategory: 'http://w3id.org/mds#dataCategory'
- dataSubcategory: 'http://w3id.org/mds#dataSubcategory'
- dataModel: 'http://w3id.org/mds#dataModel'
- geoReferenceMethod: 'http://w3id.org/mds#geoReferenceMethod'
- transportMode: 'http://w3id.org/mds#transportMode'
  ```
For the example of how the API calls are to be made, see the postman collection, where examples of the attributes are also shown.

### Postman collection
Use [Postman](https://www.postman.com) and import the collection located at `resources/docs/postman_collection.json`. Depending on your configuration changes, you need to adjust variables on collection` MDV > Variables > Current Value`. Please note, that `api_key` needs to be aligned with `EDC_API_AUTH_KEY` in the `docker-compose.yaml`
<br><br>
To test the Broker functionalities, simply execute the following steps
1. `Publish Asset 1`
2. `Publish Policy 1`
3. `Publish ContractDefinition 1`: You will see a notification about registering resource at the Broker, which will then be reflected at the [MDS Test Environment Broker](https://catalog.test.mobility-dataspace.eu/).
4. `Delete ContractDefinition 1`: You will see a notification about unregistering the resource at the Broker.

# MDS Productive environment

Change following environment variables in the `docker-compose.yaml` file. 
  ```
    EDC_BROKER_BASE_URL: https://broker.mobility-dataspace.eu/
    EDC_CLEARINGHOUSE_LOG_URL: https://clearing.mobility-dataspace.eu/messages/log
    EDC_OAUTH_TOKEN_URL: https://daps.mobility-dataspace.eu/token
    EDC_OAUTH_PROVIDER_JWKS_URL: https://daps.mobility-dataspace.eu/jwks.json
  ```
Now they are pointing to the MDS productive environment. Then follow the steps described above. Be aware that you are using the p12 certificate issued for the MDS **productive** environment.

**Please do not use the MDS Productive Environment Broker for test purposes!**