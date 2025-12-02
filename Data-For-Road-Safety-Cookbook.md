# DFRS Cookbook for First Movers

The cookbook is intended as a guide for a standard implementation in accordance with **the requirements of DFRS Tech Group**. We are recommending to use a **Connector-as-a-Service** (CaaS) with **frontend** functionalities, **Kafka streaming** as data transfer mode and (for first movers) **manual approval** as restriction mechanism.

There are also other data sharing options available. The connector can be installed on-premise. You can use the CaaS API (so-called management API) directly without the CaaS frontend. You can choose other data transfer modes and other policies. For all these variations, see the section [Useful Links](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#useful-links). The MDS team will be happy to provide an individual support if needed.

For a compact view, we integrated image previews into the text. Please click on the preview to see the full image.

* **Step 1. [Portal registration](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-1-portal-registration)** (optional, for newcomers)
* **Step 2. [CaaS ordering](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-2-caas-ordering)**
* **Step 3a. [CaaS Provider Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-3-provider-kafka-guide)**
* **Step 3b. [CaaS Consumer Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-4-consumer-kafka-guide)**

**Prerequisites:** 
1. Your organisation has signed the MDS participant agreement.
2. (For Kafka approach) You have an up and running Kafka cluster which is accessible from the internet (for providers) or a Kafka client (for consumers).

## Step 1. Portal registration.

If your organisation is DFRS particioant, but **not registered** in the MDS Portal yet, please contact our [Community Team](mailto:community@mobility-dataspace.eu) and follow [the registration process](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#invitation). Please don't use a self-registration option. 

If your organization is already registered in the MDS Portal, the Admin can register further users by [inviting them](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Administration#user-management). We recommend to grant your colleagues [Admin or Key Users rights](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#roles--rights) to allow to work with Connector-as-a-Service (CaaS). 

Feel free to contact our [Technik Team](mailto:technik@mobility-dataspace.eu) if something is not working properly during these or later steps.

## Step 2. CaaS ordering.

The CaaS is the simplest way to receive a registered and compliant connector.

If you want to order a CaaS for your organization please contact our [Technik Team](mailto:technik@mobility-dataspace.eu).

After the deployment of your CaaS, you will get a mail from our provider Think-It and find your newly registered CaaS in the Connectors list.

<a href="https://github.com/user-attachments/assets/25984fde-cba5-4bea-9834-8818ac1d5d5d"><img width=250 alt="CaaS List" src="https://github.com/user-attachments/assets/25984fde-cba5-4bea-9834-8818ac1d5d5d"/></a>

Then you can access the CaaS frontend by clicking on the symbol in the column "Frontend".

Alternatively, you can deploy the connector yourself (on-premise). In this case please follow [this guide](https://github.com/Mobility-Data-Space/mds-edc#deployment).

## Step 3a. Provider Kafka Guide.

As provider you can publish your data offer using the connector frontend. 

1. Please select `Create Data Offer` and fill in all relevant fields. The description of Kafka fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#kafka).

<a href="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822"><img width= 250 alt="Kafka" src="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822" /></a>


2. Please fill in the general information (metadata) about your asset. 

To use more metadata fields please select `Show advanced fields`. We recommend to use as much optional attibutes for the offer description as possible. The more information you provide about the data offer, the easier it will be for data consumers to find a suitable offer.

<a href="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631"><img width=250 alt="general information" src="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631" /></a>


Explanations about meaning of metadata fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes). 

**Note:** If you found typos in your metadata or would like to add some informations after the publishing, don't worry: assets are [editable](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#editing-and-deleting-of-data-offers-and-assets). However the editing feature is not intended for complete changes of the data offer. If you are going to change the data offer or essential parts of the data offer description please create a new asset.

3. For first movers we are strongly recommending to use an unrestricted policy and **the [manual approval feature](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#manual-approval)**.

<a href="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef"><img width=250 alt="manual approval" src="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef" /></a>

In this case providers always obtain a full control over own data offers, but need to take an additional manual step to approve requests from DFRS consumers.

As soon as the DFRS group within MDS is established the connector restricted policy can be defined and used instead of.  

4. Select the tab `Manual approvals` to check whether you already have requests from the consumer. 

## Step 3b. Consumer Kafka Guide.

Later you will be able to find all relevant offers in the catalog. As first mover you need to know the provider connector address. The MDS will provide this address to you as soon as the provider deploys the connector.

1. At first you need to negotiate contract. Select the `Catalog Browser` tab and paste the provider connector address. 

<a href="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967"><img width=250 alt="catalog browser" src="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967" /></a>

2. Select a relevant asset and click on `Negotiate`. After you confirm that you are agreed with providers terms and conditions. Provider should approve your request manually, so it would take time.

3. After the approval the contract will be successfully negotiated. 

4. Go to the `Contract Agreements` Tab. You should be able to see the negotiated contract.

<a href="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50"><img width=250 alt="contract agreements" src="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50" /></a>

5. Select the negotiated contract 

6. Click the `Transfer` Button 

<a href="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4"><img width=250 alt="transfer" src="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4" /></a>

7. From the `Type` dropdown list select `Kafka Streaming` 

8. Provide a callback address to connect with your client automatically or use the information in the [endpoint data reference](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data#kafka) to configure the transfer manually.

<a href="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb"><img width=250 alt="kafka" src="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb" /></a>

9. The provided Kafka topic should be available in your client. 

## Useful Links

* [How to deploy the connector on-premise?](https://github.com/Mobility-Data-Space/mds-edc/tree/main#deployment)
* [How to use CaaS API without frontend?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Access-to-API)
* [Which data offer types other than Kafka streaming are available?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#data-offer-wizard)
* [How to consume data using other transfer modes than Kafka?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data#data-transfer)
* [Which data usage policies except of manual approval are available?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#policies)
* [Description of the MDS Kafka approach](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/EDC-Kafka-Extension)


