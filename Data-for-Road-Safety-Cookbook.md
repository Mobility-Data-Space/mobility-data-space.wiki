# DFRS Cookbook for First Movers

The cookbook is intended as a guide for a standard implementation in accordance with **the requirements of DFRS Tech Group**. We are recommending to use a **Connector-as-a-Service** (CaaS) with **frontend** functionalities, **Kafka streaming** as data transfer mode and (for first movers) **manual approval** as restriction mechanism.

There are also other data sharing options available. The connector can be installed on-premise. You can use the CaaS API (so-called management API) directly without the CaaS frontend. You can choose other data transfer modes and other policies. For all these variations, see the section [Useful Links](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#useful-links). The MDS team will be happy to provide an individual support if needed.

For a compact view, we integrated image previews into the text. Please click on the preview to see the full image.

* **Step 1: [Portal Registration](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-1-portal-registration)** (optional, for newcomers)
* **Step 2: [CaaS Ordering](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-2-caas-ordering)**
* **Step 3a: [Provider Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-3a-provider-kafka-guide)**
* **Step 3b: [Consumer Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-3b-consumer-kafka-guide)**

**Prerequisites:** 
1. Your organisation has signed the MDS participant agreement.
2. (For Kafka approach) You have an up and running Kafka cluster which is accessible from the internet (for providers) or a Kafka client (for consumers).

## Step 1: Portal Registration

If your organisation is DFRS participant, but **not registered** in the MDS Portal yet, please contact our [Community Team](mailto:community@mobility-dataspace.eu) and follow [the registration process](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#invitation). Please do not use the self-registration option. 

If your organisation is already registered in the MDS Portal, the Admin can register further users by [inviting them](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Administration#user-management). We recommend to grant your colleagues [Admin or Key Users rights](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#roles--rights) to allow to work with Connector-as-a-Service (CaaS). 

Feel free to contact our [Technik Team](mailto:technik@mobility-dataspace.eu) or just [open a new issue](https://github.com/Mobility-Data-Space/mds-edc/issues) if something is not working properly during these or later steps.

## Step 2: CaaS Ordering

The CaaS is the simplest way to receive a registered and compliant connector and is free of charge for MDS participants.

If you want to order a CaaS for your organisation, please use the button "Add CaaS" below the connector list. In order to streamline our setup, please ensure that the requested CaaS aligns with your immediate project needs.

After the deployment of your CaaS, you will get an email from our provider Think-It and find your newly registered CaaS in the connectors list.

<a href="https://github.com/user-attachments/assets/25984fde-cba5-4bea-9834-8818ac1d5d5d"><img width=250 alt="CaaS List" src="https://github.com/user-attachments/assets/25984fde-cba5-4bea-9834-8818ac1d5d5d"/></a>

Then you can access the CaaS frontend by clicking on the symbol in the column "Frontend".

Alternatively, you can deploy the connector yourself (on-premise). In this case, please follow [this guide](https://github.com/Mobility-Data-Space/mds-edc#deployment).

## Step 3a: Provider Kafka Guide

As a provider, you can publish your data offer using the connector frontend. 

1. Please select `Create Data Offer` and fill in all relevant fields. The description of Kafka fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#kafka).

<a href="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822"><img width= 250 alt="Kafka" src="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822" /></a>

If you are using CaaS you need additionally contact our provider to allow [external OAuthBearer token/JWKS endpoint URLs ](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/kafka.md#oauthbearer-allowed-urls)

2. Please fill in the general information (metadata) about your asset. 

As DFRS participant please use the tag `DFRS` to describe your offer. In the case you are providing your data via Kafka we also recommend to use the tag `Kafka` additionally or at least mention this in the asset description.

To use more metadata fields, please select `Show advanced fields`. We recommend to use as much optional attibutes for the offer description as possible to make it easier for data consumers to find your offer.

<a href="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631"><img width=250 alt="general information" src="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631" /></a>

Explanations about the meaning of each metadata field can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes). 

**Note:** If you find typos in your metadata or would like to add some informations after the publishing, don't worry: assets are [editable](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#editing-and-deleting-of-data-offers-and-assets). However, the editing feature is not intended for complete changes of the data offer. If you want to change the data offer or essential parts of the data offer description, please create a new asset and delete the old one.

3. For first movers we are strongly recommending to use an unrestricted policy and **the [manual approval feature](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#manual-approval)**.

<a href="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef"><img width=250 alt="manual approval" src="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef" /></a>

In this way, providers always obtain a full control over the own data offers and can manually approve the requests from DFRS consumers.

As soon as the DFRS group within MDS is established, the connector restricted policy can be applied instead of manual approval.  

4. Select the tab `Manual approvals` to check whether you already have requests from the consumer. 

## Step 3b: Consumer Kafka Guide

1. Find a relevant offers in our catalog, e.g. use the word "DFRS" for the search.

2. Then you need to negotiate contract. Select the `Catalog Browser` tab and paste the provider connector address. 

<a href="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967"><img width=250 alt="catalog browser" src="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967" /></a>

3. Select a relevant asset and click on `Negotiate`. Please confirm that you agree with the provider's terms and conditions. The provider will now receive and approve your request. To speed up the process, please feel free to send a brief message to your contact at the provider regarding your request, as the system does not send an automatic notification.

Note: Please do not submit duplicate requests, but simply wait for the approval. You can verify that your request was successfully sent at any time in the Connector area under `Contract Negotiations`. The request will remain in the 'REQUESTED' status until approved.

4. After the approval by the provider, the contract is successfully negotiated. 

5. Go to the `Contract Agreements` tab. You are now able to see the negotiated contract.

<a href="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50"><img width=250 alt="contract agreements" src="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50" /></a>

6. Select the negotiated contract.

7. Click on the `Transfer` button.

<a href="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4"><img width=250 alt="transfer" src="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4" /></a>

8. Select `Kafka Streaming` from the `Type` dropdown list. 

9. Provide a callback address to automatically connect with your client or use the information in the [endpoint data reference](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data#kafka) to manually configure the transfer.

<a href="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb"><img width=250 alt="kafka" src="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb" /></a>

10. The provided Kafka topic is now available in your client. Additionally you can find all relevant information in the Tab `EDRs.`

## Useful Links

* [How to deploy the connector on-premise?](https://github.com/Mobility-Data-Space/mds-edc/tree/main#deployment)
* [How to use CaaS API without frontend?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Access-to-API)
* [Which data offer types other than Kafka streaming are available?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#data-offer-wizard)
* [How to consume data using other transfer modes than Kafka?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data#data-transfer)
* [Process flows for different data transfer modes](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/README.md)
* [Which policies are available besides manual approval?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#policies)
* [Description of the MDS Kafka extension](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/kafka.md)