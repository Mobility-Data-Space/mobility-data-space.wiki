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

To configure and deploy a connector, a certificate is required. Therefore, the on-premise installation starts with issuing a certificate, which is done via the MDS Portal.

Visit the Connectors page in the MDS Portal and click on “Register Connector”.
 
![on-premise-installation-1](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/ada9522e-dc8d-458d-bef0-7b6849e75b3e)

Fill out the registration-mask. Make sure to provide the correct connector endpoint URL, which arises after or when deploying the connector.
 
![on-premise-installation-2](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/a15e2a2a-7385-4a5a-a6c2-c23237641e38)

Fill out the registration-mask. Make sure to provide the correct connector base URL. Example base URL: https://test-connector.hosting-environment.io/ (For further information click on the "?" icon)

![on-premise-installation-2](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/c84a680d-6d12-4479-87c6-864e6d82e2e2)

Click on “Generate & Download Certificate” and fill out the certificate generation form. All fields are mandatory.

![on-premise-installation-3](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/67b72c9a-84dc-4603-a5fb-66e7e0c2a843)

Click on “Generate & Download” to receive the certificate. The certificate will automatically be filled into the respective field in the registration form and the download will be triggered. In case the download failed or was aborted, the "Download Certificate" button can be used to download the certificate again. Click on “Register” to finalize the connector registration process.

The Connectors page should now display the registered connector.

![on-premise-installation-4](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6ecff20c-ee3b-42e3-9313-06f9f53ad7f0)

## Installation guide

We recommend to use the MDS Version of the Eclipse Dataspace Connector, which is used as reference for configuration. Nevertheless, you can use any other connector which is compatible with the MDS EDC, MDS DAPS, MDS Catalog and MDS Logging House.

A deployment guide for self-hosting a functional MDS EDC can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/2.-Step-(Configuration)-MDS-EDC).