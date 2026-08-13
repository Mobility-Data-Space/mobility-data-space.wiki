
## Connectors

The Eclipse Dataspace Components (EDC) Connector is the key component for connecting to the MDS and providing and consuming data.
There are two options to access the MDS with:

- Connector-as-a-Service (CaaS)
- On-premise installation
<br/>

### Connector-as-a-Service 

A CaaS is a cloud-based service that enables integration and data exchange between different systems and applications in a very easy way. In this case: The MDS facilitates smooth data communication and exchange in between the MDS members.

Together with our partner Think-it we provide a platform that acts as a mediator between your system and those of other MDS members. Thus, the CaaS helps you to reduce the complexity of integrating and exchanging data, as no own operating environment and no detailed IT-knowledge is needed. 

CaaS is the simplest way to use a registered and compliant connector. To support your data-driven project, the MDS is pleased to provide CaaS to all relevant project partners.

We recommend speaking with your MDS contact to begin. Once the purpose and use case are defined, please use the 'Add CaaS' button on the Connector page of the MDS Portal. Following MDS approval, a CaaS instance will be automatically deployed for you, and you will be notified via email once your instance is ready to use and find your newly registered CaaS in the Connectors list.

<img width="949" height="368" alt="image" src="https://github.com/user-attachments/assets/e8b7c84a-dca5-44d3-9dea-a5a3eff5609b" />

Then you can access the CaaS UI by clicking on the symbol in the column "Frontend".

<br/>

### On-premise installation

In order to start the deployment, you need to define a (sub)domain for your connector. Through this domain your connector will be exposed to the internet and it will be the base-url (so called dsp endpoint) of the connector.

Then you need to register your Connector in the portal. For this purpose click `Add On-Prem Connector`.

<img width="956" height="368" alt="image" src="https://github.com/user-attachments/assets/1da91505-44b2-4c64-91ed-8ce8fbfa2cdc" />



Fill out the "Add  Details" form and click `Next` to proceed.

<img width="571" height="422" alt="image" src="https://github.com/user-attachments/assets/72bfa6f9-f6ad-4465-a91e-aadb7d48281c" />

After entering your Connector details, you now need to give the stated information in the "Generate Certificate" form and click `Generate & Download Certificate`.

<img width="574" height="435" alt="image" src="https://github.com/user-attachments/assets/61fec542-a523-4402-bff8-a1553ac8c10a" />

The certificate will automatically be filled into the respective field in the registration form and the download will be triggered. You will need the cerificate later during the Connector setup.

Click on `Register Connector` to finalize the connector registration process.

<img width="572" height="437" alt="image" src="https://github.com/user-attachments/assets/70010a0d-2326-4564-93e4-9e61280dcb85" />


<img width="572" height="434" alt="image" src="https://github.com/user-attachments/assets/a45be94f-27f3-4040-b875-82e51173254e" />

We recommend saving this data temporarily, you will need it later during the Connector setup.

Find your newly registered Connector in the "Connectors" list.

<img width="909" height="348" alt="image" src="https://github.com/user-attachments/assets/5eda2ce0-a6a2-472a-a32c-12dada41a305" />
<br/>

#### 3. Setup and configure the connector

A deployment guide for self-hosting a functional MDS EDC can be found [here](https://github.com/Mobility-Data-Space/mds-edc/tree/main?tab=readme-ov-file#deployment).

If you want additionally deploy the MDS EDC UI, it is available [here](https://github.com/Mobility-Data-Space/mds-edc-ui).
