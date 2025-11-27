## Environments

The MDS Portal provides different deployment environments for you to use.
Environments can be switched via the selector in the top bar of the MDS Portal.

![environment-selector](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/1351d31d-5dd2-4f23-86b4-05283e8a56ec)

The selection is global and affects all areas of the portal that deal with connectors.

<br/>

## Connectors

The Eclipse Dataspace Components (EDC) Connector is the key component for connecting to the MDS and providing and consuming data.
There are two options to access the MDS with:

- Connector-as-a-Service (CaaS)
- On-premise installation
<br/>

### Connector-as-a-Service 

A CaaS is a cloud-based service that enables integration and data exchange between different systems and applications in a very easy way. In this case: The MDS facilitates smooth data communication and exchange in between the MDS members.

Together with our partner Think-it we provide a platform that acts as a mediator between your system and those of other MDS members. Thus, the CaaS helps you to reduce the complexity of integrating and exchanging data, as no own operating environment and no detailed IT-knowledge is needed. 

The CaaS is the simplest way to receive a registered and compliant connector.

If you want to order a CaaS for your organization please [contact us](mailto:technik@mobility-dataspace.eu). 

Later you will have a possibility to order CaaS through the portal automaically, but for now please use our contact address.

After the deployment of your CaaS, you will get a mail from our provider and find your newly registered CaaS in the Connectors list.

![connector-list-with-example-caas](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/aff1a48c-7dad-4dcc-8927-2a85bedc01f2)

Then you can access the CaaS UI by clicking on the symbol in the column "Frontend".

<br/>

### On-premise installation

In order to start the deployment, you need to define a (sub)domain for your connector. Through this domain your connector will be exposed to the internet and it will be the base-url (so called dsp endpoint) of the connector.

Then you need to register your Connector in the portal. For this purpose click `Add Connector`.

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

We recommend saving this data temporarily, you will need it later during the Connector setup.

Find your newly registered Connector in the "Connectors" list.

![connector-list-with-example-edc](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d96cd622-c9ba-46f6-a5f2-06da304b0de2)
<br/>

#### 3. Setup and configure the connector

A deployment guide for self-hosting a functional MDS EDC can be found [here](https://github.com/Mobility-Data-Space/mds-edc/tree/main?tab=readme-ov-file#deployment).

Ig you want additionally deploy the MDS EDC UI, it is available [here](https://github.com/Mobility-Data-Space/mds-edc-ui).
