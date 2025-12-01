# DFRS Cookbook for First Movers

* **Step 1.** [Portal registration](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-1-portal-registration) (optional, for newcomers).
* ** Step 2.** [CaaS ordering](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-2-caas-ordering)
* **Step 3.** [Provider Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-3-provider-kafka-guide)
* **Step 4.** [Consumer Kafka Guide](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-For-Road-Safety-Cookbook#step-4-consumer-kafka-guide)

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

<img alt="CaaS List" src="https://github.com/user-attachments/assets/25984fde-cba5-4bea-9834-8818ac1d5d5d" />

Then you can access the CaaS frontend by clicking on the symbol in the column "Frontend".

Alternatively, you can deploy the connector yourself (on-premise). In this case please follow [this guide](https://github.com/Mobility-Data-Space/mds-edc#deployment).

Please 

## Step 3. Provider Kafka Guide.

As provider you can publish your data offer using the connector frontend. 

1. Please select `Create Data Offer` and fill in all relevant fields. The description of Kafka fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#kafka).

<img alt="Kafka" src="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822" />

2. Please fill in the general information (metadata) about your asset. 

To use more metadata fields please select `Show advanced fields`. We recommend to use as much optional attibutes for the offer description as possible. The more information you provide about the data offer, the easier it will be for data consumers to find a suitable offer.

<img alt="general information" src="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631" />

Explanations about meaning of metadata fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes). 

3. For first movers we are strongly recommending to use an unrestricted policy and **the [manual approval feature](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#manual-approval)**.

<img alt="Manual approval" src="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef" />

In this case providers always obtain a full control over own data offers, but need to take an additional manual step to approve requests from DFRS consumers.

As soon as the DFRS group within MDS is established the connector restricted policy can be defined and used instead of.  

4. Select the tab `Manual approvals` to check whether you already have requests from the consumer.

Same steps can be performed [without frontend](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/kafka.md) if desired.

It is allowed to use [other data offer types](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#data-offer-types), such as REST-API, Amazon S3 or Azure Blob Storage if applicable,** but [TBD]**

## Step 4. Consumer Kafka Guide.
