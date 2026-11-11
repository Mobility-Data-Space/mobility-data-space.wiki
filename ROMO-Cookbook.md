This cookbook serves as a practical guide for onboarding and sharing data on road safety and asset management within the ROMO project hosted on the Mobility Data Space (MDS).

Currently, we recommend to rely on a **Connector-as-a-Service (CaaS)** with a web frontend. For data exchange, two transfer modes are supported: **Kafka Streaming** and **HTTP REST-API**.

For access control, we currently recommend to rely on **manual approval** so providers maintain full, direct control over their data offers. Please note that manual approval is a temporary mechanism for first movers: starting in early 2027, ROMO and MDS will transition to **decentralized identities and group management with group policies**.

## Prerequisites

Before getting started, ensure the following requirements are met:

### 1. General & Organizational Requirements
* **MDS Participation:** Your organization has signed the MDS participant agreement and is registered as a participant in the Mobility Data Space.

### 2. Technical Infrastructure Requirements

Depending on your role (Provider or Consumer) and chosen transfer mode, your technical infrastructure must fulfill the following criteria:

* **For HTTP REST-API Mode:**
  * **Providers:** An operational HTTP REST server/endpoint accessible to the connector.
  * **Consumers:** An HTTP/REST API client capable of handling response payloads.

* **For Kafka Streaming Mode:**
  * **Consumers:** A functional Kafka client capable of connecting to internet-accessible endpoints.
  * **Providers (Kafka Configuration):** An up-and-running Kafka cluster accessible from the internet, meeting the following specifications:
    * Kafka broker configured with **SASL_PLAINTEXT** and **OAUTHBEARER** support.
    * Integrated **OIDC provider** for client registration and token validation.
    * **Kafka ACLs** enabled on the broker level for fine-grained topic access control.

## Step 1: Portal Registration

If your organisation is a ROMO participant, but not registered in the MDS Portal yet, please contact our [Community Team](community@mobility-dataspace.eu) and [follow the registration process](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#invitation). Please note that invitation links **expire after 12 hours.**

If your organisation is already registered in the MDS Portal, the Admin can register further users by [inviting them](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Administration#user-management). We recommend granting your colleagues [Admin or Key User rights](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#roles--rights) to allow them to work with Connector-as-a-Service (CaaS).

Feel free to contact our [Tech Support](technik@mobility-dataspace.eu) if something is not working properly during these or later steps.

## Step 2: CaaS Ordering

The Connector-as-a-Service (CaaS) is the simplest way to receive a registered and compliant connector and is free of charge for MDS participants.

If you want to order a CaaS for your organisation, please use the button **"Add CaaS"** below the connector list in the MDS Portal. In order to streamline our setup, please ensure that the requested CaaS aligns with your immediate project needs for ROMO.

Following MDS approval, a CaaS instance will be automatically deployed for you, and you will be notified via email once your instance is ready to use and find your newly registered CaaS in the Connectors list.

Then you can access the CaaS frontend by clicking on the symbol in the column **"Frontend"**.

*Note: Alternatively, you can deploy the connector yourself on-premise. In this case, please follow [this guide](https://github.com/Mobility-Data-Space/mds-edc#deployment).*

## Step 3.1: Provider Guide

As a provider, you can publish your data offers via the connector front end.

1. Select `Create Data Offer` and complete all relevant fields. 

Select `REST-API Endpoint` if you are planning to use a REST-API method.

Select `Kafka Streaming` if you are planning to use Kafka.

**Note: **A detailed breakdown of the Kafka configuration fields is available [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#kafka).

<a href="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822"><img width=250 alt="Kafka" src="https://github.com/user-attachments/assets/51d4c1aa-5295-4610-98b9-22b1335ab822" /></a>

If you are using CaaS for Kafka Streaming, you must also contact our provider to allow [external OAuthBearer token/JWKS endpoint URLs](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/kafka.md#oauthbearer-allowed-urls).

2. Enter the general metadata for your asset.

As a ROMO participant, please apply the tag `ROMO` to label your offer. If you are providing data via Kafka, we also recommend adding the tag `Kafka` or explicitly stating this in the asset description.

Click `Show advanced fields` to reveal additional metadata options. We recommend completing as many optional attributes as possible so that potential consumers can discover your offer more easily.

<a href="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631"><img width=250 alt="general information" src="https://github.com/user-attachments/assets/6715a7bb-7caf-4444-8575-4b4aaa1fb631" /></a>

Detailed explanations for each metadata attribute are documented [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes).

**Note:** If you spot typos or wish to append information after publishing, existing assets remain [editable](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#editing-and-deleting-of-data-offers-and-assets). However, this feature is not intended for sweeping revisions. If you need to make fundamental changes to the data offer or its scope, please publish a new asset and delete the previous one.

3. For early adopters, we strongly recommend applying an unrestricted policy combined with the **[manual approval feature](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#manual-approval)**.

<a href="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef"><img width=250 alt="manual approval" src="https://github.com/user-attachments/assets/e6911371-e0db-44dd-ae28-55e093f2a3ef" /></a>

This ensures providers retain end-to-end control over their data offerings, allowing each inbound request from ROMO consumers to be reviewed and approved manually.

The MDS will in the near future implement group claims which can replace manual approvals, however it will be possible to use both restrictions together.

4. Open the `Manual approvals` tab to review and manage incoming consumer requests.

## Step 3.2.1: Consumer Kafka Guide

1. Search for relevant offers in the catalog (e.g., filter by the keyword "ROMO")  and copy a provider connector endpoint from the `Provider and Conditions` tab .

2. Initiate contract negotiation: Navigate to the `Catalog Browser` tab and enter the provider connector endpoint.

<a href="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967"><img width=250 alt="catalog browser" src="https://github.com/user-attachments/assets/ae8252ba-20c2-4b13-afb4-bee48c519967" /></a>

3. Select the required asset and click `Negotiate`. Confirm your acceptance of the provider's terms and conditions. The provider will then review and approve your request. Because the system does not dispatch automated notifications, we recommend sending a brief note directly to your provider contact to accelerate the approval process.

**Note:** Please avoid submitting duplicate requests and wait for the provider's confirmation. You can track the status of your request at any time under the `Contract Negotiations` tab; it will remain in `REQUESTED` status until approved.

4. Once the provider grants approval, the contract negotiation is complete.

5. Navigate to the `Contract Agreements` tab to view the finalized agreement.

<a href="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50"><img width=250 alt="contract agreements" src="https://github.com/user-attachments/assets/39444df6-8fcd-459e-b83e-bf798c287d50" /></a>

6. Select the negotiated agreement.

7. Click the `Transfer` button.

<a href="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4"><img width=250 alt="transfer" src="https://github.com/user-attachments/assets/6737e48d-2bf9-4396-bc92-c5614f1f18b4" /></a>

8. Select `Kafka Streaming` from the `Type` dropdown menu.

9. Enter a callback address to connect automatically with your client, or use the details in the [Endpoint Data Reference](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data#kafka) to configure the data transfer manually.

<a href="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb"><img width=250 alt="kafka" src="https://github.com/user-attachments/assets/dfd303d4-e328-421a-b2b9-111c8274efeb" /></a>

10. The provisioned Kafka topic is now accessible in your client. All relevant configuration details can be found under the `EDRs` tab.

**Note**: There is no need to repeat this step as long as the credentials for Kafka cluster access remain valid. Please avoid running scripts with short retry intervals here.

## Step 3.2.2: Consumer HTTP REST-API Guide

As a consumer, you can receive data via HTTP REST-API using either a **Push** or a **Pull** transfer.

1. Find relevant offers in the MDS catalog (e.g., search for the tag `ROMO`) and copy a provider connector endpoint from the `Provider and Conditions` tab .
2. Negotiate the contract:
   * Select the **Catalog Browser** tab on the connector UI and enter the provider connector endpoint.
   * Select the relevant asset and click on **Negotiate**.
   * Confirm that you agree with the provider's terms and conditions. The provider will now receive your request for manual approval. Because the system does not dispatch automated notifications, we recommend sending a brief note directly to your provider contact to accelerate the approval process.

**Note:** Please avoid submitting duplicate requests and wait for the provider's confirmation. You can track the status of your request at any time under the `Contract Negotiations` tab; it will remain in `REQUESTED` status until approved.
 
3. After approval by the provider, go to the **Contract Agreements** tab to find the negotiated contract.
4. Select the contract and click on the **Transfer** button.

As a consumer, you can receive data pushed directly to your own endpoint using the connector frontend.

### Option A: Push Transfer
In a **Push** transfer, the provider sends the data directly to the consumer’s endpoint. To initiate a Push transfer, fill in the following fields:

* **Type:** The transfer type: REST-API Endpoint.
* **Method:** The HTTP method used to send the data (e.g., `POST`).
* **Base URL:** The consumer’s endpoint that will receive the pushed data. This field is mandatory.
* **Headers / Authentication:** If your data-sink is protected by, for example, required headers or authentication, these can also be added in here.

Click to start the transfer. The provider's connector will push data directly to your configured endpoint.

### Option B: Pull Transfer
In a **Pull** transfer, the consumer retrieves the data from the provider. Pull is typically used when the consumer initiates the data request and the provider exposes an endpoint where the data can be retrieved.

**Note:** Only the first part of the two-step pull process is supported through the frontend.

1. Select the transfer type **REST-API Endpoint**.
2. Activate the checkbox **Data address PULL**:
   * Check this box to switch the transfer mode to Pull and start the transfer.
3. As an answer, you will receive an **EDR (Endpoint Data Reference)** from the provider, which contains the provider's endpoint and an authorization token (if authorization is needed). These are available under the **EDRs** tab in the connector UI.
4. **Final Step:** The final step to actively retrieve the data using the EDR credentials can be done using the [Management API](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/http-data.md#3-data-retrieval).

## Useful Links

* [How to deploy the connector on-premise?](https://github.com/Mobility-Data-Space/mds-edc/tree/main#deployment)
* [How to use CaaS API without frontend?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Access-to-API)
* [Process flows for different data transfer modes, especially PUSH and PULL](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/README.md)
* [Which policies are available besides manual approval?](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#policies)
* [Description of the MDS Kafka extension](https://github.com/Mobility-Data-Space/mds-edc/blob/main/docs/usage/mds_transfer_modes/kafka.md)
