# Connector-as-a-Service (CaaS)

## Request CaaS

If you are interested in a Connector as a Service (CaaS), please send an email to: community@mobilitydataspace.eu

The MDS then decides whether you are entitled to a MDS CaaS.

The MDS then sends the order to the CaaS operator ([sovity](https://sovity.de/)) so that the CaaS operator can set up a CaaS for you.

After the successful deployment of your CaaS, you will receive an email with all the necessary information from the CaaS operator.

## Configure CaaS

During the process, information must be provided, such as information about the company for which the CaaS is being put into operation.

Additionaly you can choose which MDS environment the CaaS should be connected to. For example, the CaaS can be embedded in the test-environment or directly in the production-environment.

If, in addition to access to the UI of the CaaS, you also need direct access to the backend APIs, called Management-API in the EDC, you can also request this and the CaaS operator will also provide you with these access information, if not done automatically.

## Navigate to your CaaS

The email you receive from the CaaS operator contains all the information you need to access the CaaS. If you have any questions, you can either contact the MDS or the operator directly.

# On-premise installation

## Issue certificate

To configure and deploy a connector a certificate is required. Therefore the on-promise installation starts with issuing a certificate, which is done via the Authority Portal.

Visit the Connectors page in the Authority Portal and click on “Register Connector”.
 
![on-premise-installation-1](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/e0e19d93-01e8-458a-a19d-484f93411e80)

Fill out the registration-mask. Make sure to provide the correct connector endpoint URL, which arises after or when deploying the connector.
 
![on-premise-installation-2](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/a15e2a2a-7385-4a5a-a6c2-c23237641e38)

Click on “Generate & Download Certificate”. Fill out the certificate generation form. All fields are mandatory.

![on-premise-installation-3](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/00744520-b245-4856-ad13-4fcb244b78e6)
 
Click on “Generate & Download” to receive the certificate. The certificate will automatically be attached to the connector registration process. Click on “Register” to finalize the connector registration process.

The Connectors page should now display the registered connector. 

![on-premise-installation-4](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6a11c8fb-806b-4f57-bd65-4cc9f3a6a4d1)

## Installation guide

We recommend to use the MDS Version of the Eclipse Dataspace Connector, which is used as reference for configuration. Nevertheless, you can use any other connector which is compatible with the MDS EDC, MDS DAPS, MDS Catalog and MDS Logging House.

A deployment guide for self-hosting a functional MDS EDC can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/2.-Step-(Configuration)-MDS-EDC).