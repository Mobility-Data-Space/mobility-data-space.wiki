## Environments

The MDS Portal provides different deployment environments for you to use.
Environments can be switched via the selector in the top bar of the MDS Portal.

![environment-selector](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/1351d31d-5dd2-4f23-86b4-05283e8a56ec)

The selection is global and affects all areas of the portal that deal with connectors.
Also, the amount of free CaaS is limited per environment.

<br/>

## Connectors

The Eclipse Dataspace Components (EDC) Connector is the key component for connecting to the MDS and providing and consuming data.
There are two options to access the MDS with:

- Connector-as-a-Service (CaaS)
- On-premise installation
<br/>

### Connector-as-a-Service 

A CaaS is a cloud-based service that enables integration and data exchange between different systems and applications in a very easy way. In this case: The MDS facilitates smooth data communication and exchange in between the MDS members.

Together with our partner sovity we provide a platform that acts as a mediator between your system and those of other MDS members. Thus, the CaaS helps you to reduce the complexity of integrating and exchanging data, as no own operating environment and no detailed IT-knowledge is needed. 

The CaaS is the simplest way to receive a registered and compliant connector.

If you seek to add a CaaS to your organization in the MDS, click `Add Connector`.

![add-connector](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/8ace87ce-d293-4b0c-98fb-64511acba9c6)

Select `I need a connector`.

![choose-connector-registration](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/4cc0d12a-d38a-4c82-a01d-93bc0bda9410)

In case the amount of free connectors for the selected environment is not exceeded, you will be able to proceed with the registration.

<img width="609" alt="request-caas" src="https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6e1114b0-0486-4f74-9cc4-5aea4f475c20">

Fill out the CaaS details and click `Request CaaS`.

<img width="969" alt="request-caas-form" src="https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/91eedc35-7d81-4a19-92af-7de0387e2692">

After the registration, you will find your newly registered CaaS in the Connectors list.
The provisioning process of your new connector may take some time. The current status can be tracked in the connector details.

![connector-list-with-example-caas](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/aff1a48c-7dad-4dcc-8927-2a85bedc01f2)

The creating user is registered in sovity Keycloak and receives an invitation via email.

![image](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9bcdde43-1aa4-41b6-ace6-aafd943bdc98)

Once the account has been confirmed, a password and 2FA has been set up, users can log in with the chosen credentials
- https://portal-main.prod-sovity.azure.sovity.io/

![image](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/87250de8-c91d-45de-8137-e9cd854ed814)

After logging into the portal and clicking on Connectors, you can see the list of your connectors and, for example, use this list to access the frontend of your CaaS.

![image](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/2e090eb6-880a-4f49-8ede-4c1b4915f88c)
<br/>

### On-premise installation

The installation of an on-premise connector consists of three steps:

1. Plan your deployment
2. Register your connector. 
3. Set up and configure the connector.


#### 1. Plan your deployment
In order to start the deployment, you need to define a (sub)domain for your connector. Through this domain your connector will be exposed to the internet and it will be the base-url of the connector's management-API.
In order to secure the access to your connector, please follow our [guidelines](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Setup-MDS-EDC-Connector#tips-for-a-deployment-in-the-company-infrastructure).


#### 2. Register your connector

If you seek to add a Connector to your organization in the MDS, click `Add Connector`.

![add-connector](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/0c7c6837-6916-4119-937b-68582a2d3278)

Select `I have a connector`.

![choose-connector-registration](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/5ce7abed-034d-4477-9dc0-edbc91b61502)

Fill out the "Add Connector Details" form and click `Next` to proceed.

![register-connector-form](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/912b06ec-e61e-4506-828a-2598bf8017ec)

After entering your Connector details, you now need to give the stated information in the "Generate Certificate" form and click `Generate & Download Certificate`.

![register-connector-generate-certificate](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/95c21bdb-aa42-495a-b0c4-231616f7b26f)

The certificate will automatically be filled into the respective field in the registration form and the download will be triggered. You will need the cerificate later during the Connector setup.

Click on `Register Connector` to finalize the connector registration process.

![register-connector-finish](https://github.com/Mobility-Data-Space/mobility-data-space/assets/150146110/0cefb130-a1a6-4209-afef-d57c91fe8923)

We recommend saving this data temporarily, you will need it later during the Connector setup. On the following page you will find further instructions on how to set up your on-premise Connector and a link to the open-source repository edc-extensions providing all you need to set up your Connector.

Find your newly registered Connector in the "Connectors" list.

![connector-list-with-example-edc](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d96cd622-c9ba-46f6-a5f2-06da304b0de2)
<br/>

#### 3. Setup and configure the connector

We recommend using the MDS version of the Eclipse Dataspace Connector, which is used as reference for configuration. Nevertheless, you can use any other connector which is compatible with the EDC, MDS Catalogue and MDS Logging House.

A deployment guide for self-hosting a functional MDS EDC can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Setup-MDS-EDC-Connector).