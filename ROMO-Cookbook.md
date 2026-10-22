This cookbook serves as a practical guide for onboarding and sharing road safety data within the ROMO project hosted on the Mobility Data Space (MDS).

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

If your organisation is a ROMO participant, but not registered in the MDS Portal yet, please contact our [Community Team](community@mobility-dataspace.eu) and [follow the registration process](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#invitation). Please do not use the self-registration option.

If your organisation is already registered in the MDS Portal, the Admin can register further users by [inviting them](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Administration#user-management). We recommend granting your colleagues [Admin or Key User rights](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Registration-in-MDS-Portal#roles--rights) to allow them to work with Connector-as-a-Service (CaaS).

Feel free to contact our [Tech Support](technik@mobility-dataspace.eu) if something is not working properly during these or later steps.

## Step 2: CaaS Ordering

The Connector-as-a-Service (CaaS) is the simplest way to receive a registered and compliant connector and is free of charge for MDS participants.

If you want to order a CaaS for your organisation, please use the button **"Add CaaS"** below the connector list in the MDS Portal. In order to streamline our setup, please ensure that the requested CaaS aligns with your immediate project needs for ROMO.

Following MDS approval, a CaaS instance will be automatically deployed for you, and you will be notified via email once your instance is ready to use and find your newly registered CaaS in the Connectors list.

Then you can access the CaaS frontend by clicking on the symbol in the column **"Frontend"**.

*Note: Alternatively, you can deploy the connector yourself on-premise. In this case, please follow [this guide](https://github.com/Mobility-Data-Space/mds-edc#deployment).*