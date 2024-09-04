### Why can't I just use [EDC Connector](https://github.com/eclipse-edc/Connector)?

Unfortunately the Eclipse Dataspace Components Connector is not compatible with MDS central components. Therefore, we developed extensions which allow an interaction between the EDC and the MDS central components. Additionally, the MDS EDC Frontend provides several enhancements, necessary for MDS interaction.

<br/>

### What should the variable EDC_OAUTH_CLIENT_ID look like?

`EDC_OAUTH_CLIENT_ID: 7X:7Y:...:B2:94:keyid:6A:2B:...:28:80`

<br/>

### Postman collection

Use [Postman](https://www.postman.com/) and import the [collection](https://github.com/sovity/edc-extensions/blob/main/docs/api/postman_collection.json). Depending on your configuration changes, you need to adjust variables on collection `MDV > Variables > Current Value`. Please note, that `api_key` needs to be aligned with `EDC_API_AUTH_KEY` in the docker-compose.yaml

<br/>

### Can I run a connector locally and consume data from an online connector?

No, it is not possible. Either both connectors should run locally or both connectors should be online to exchange data.

<br/>

### Can I consume data from my own connector?

No, you need two connectors in the same environment to test the provider-consumer chain. 

**As data consumer** you can use the permanently available MDS connector as data provider in the test environment (just insert the address https://mds-test-next-001.prod-sovity.azure.sovity.io/api/dsp in the field Catalog Browser/Connector Endpoint of your connector).

**As data provider with on-prem connector** you can additionally request a CaaS in the same environment and use this CaaS as consumer connector.

**As data provider with CaaS** you need support from another MDS participant who already has a connector in the same enivronment or support from the MDS. In the last case please [open the ticket](https://support.mobility-dataspace.eu/) with an exact description what should be tested.

<br/>

### Can I change the MDS Id in my on-prem connector on-the-fly?

No. Especially if you are provider and already have successfully negotiated contracts. On-the-fly change of the MDS Id (MY_EDC_PARTICIPANT_ID) will cause inconsistencies. If you want to re-start your connector with a new MDS ID you have to clean up the deployment before (all containers, images, volumes shall be deleted).

<br/>

### I have a new phone. How can I log in to my portal account?

If you change the device used to perform the two factor authentification the configuration of the One Time Passcode (OTP) has to be reset. To reset your OTP-Configuration please get in touch with your contact person at the MDS. If you are unsure on whom to contact please use this [form](https://mobility-dataspace.eu/contact) to get in touch with us.

<br/>

### Do you have any further questions?

Please don't hesitate to contact us via the [MDS Support System](https://support.mobility-dataspace.eu/)