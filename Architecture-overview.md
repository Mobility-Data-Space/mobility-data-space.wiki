![Architecture Overview](https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/5056682e-b419-49cf-b084-826cead75085)

## Connector 
A connector is a software component for data exchange in data spaces. As a dedicated point of data exchange and the enforcement of usage policies, the connector is the central component of the data space concept. It enables a participant to access the data space. 

<br/>

## CaaS (Connector as a service)
The Connector-as-a-Service (CaaS) is a data space connector that is provided as a service in the MDS design. <br/>
The CaaS is intended to simplify access to the data space for participants. If this offer is made use of, the participant does not have to install a connector in their own environment. <br/>
The CaaS is based on the current operating version of the MDS Connector and has all its basic functionalities. The CaaS is currently provided in a free version to all MDS members once each in the test and productive environment and can be easily requested via the user interface in the MDS portal.

<br/>

## Metadata Broker (Catalogue)
The metadata broker is a service for displaying and searching metadata of data offers that are available in the data space. The broker features a crawling mechanism that periodically retrieves data offers from all known connectors and lists them in the broker's UI. If a connector is unreachable, the associated data offers in the broker are displayed as offline. If the connection cannot be restored for an extended period, the data offers from the connector will no longer be displayed in the broker until the connector is online again. This approach ensures that only actually available data offers are displayed and that temporary unavailability is clearly identifiable.

<br/>

## Logging House
The logging house (LH) acts as an intermediary in the data space ecosystem. Connectors can communicate with the logging house via an existing EDC extension. There is a legal obligation for connectors used in the MDS to use this logging house extension. The LH logs contract agreements and transactions. This means that the transaction partner, time and description of the asset (metadata) can be traced at the time the contract is signed. Both transaction partners and the MDS as Data Space Authority have access to the log files.

<br/>

## DAPS (Dynamic Attribute Provisioning Service)
The DAPS is the attribute server that issues OAuth2 access tokens that you need to access the services and data of other connectors. The protocol enables connectors to authenticate themselves at the DAPS with their X509 certificate and in return receive an access token with which they can access other connectors. The requested connector itself always makes the decision about permitted access, not the DAPS. The DAPS only manages the attributes of the registered connectors.

<br/>

## MDS Portal
The MDS portal includes a wide range of functionalities, which are relevant for participants: rights and roles management, a status overview of the system components (dashboard), news, generating reports, ordering a CaaS, generating a connector certificate and automatic registration of the connector in DAPS/Broker.

<br/>

# Environments
There are two separate environments of the Mobility Data Space. There is a test environment and a productive environment. As the name implies, the test environment is used to test new connectors and resources. If you implement or install a new connector, you should first test it in the test environment. **Important: The productive environment shall only be used for productive use and not for test purposes.**

## Components in the test environment
* Catalogue (website for human user's browsing): https://catalog-next.test.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps-next.test.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/token (EDC token URL); https://daps-next.test.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/certs (EDC JWKS URL)
* Logging House (technical endpoint for  connector configuration): https://clearing-next.test.mobility-dataspace.eu

## Components in the productive environment
* Catalogue (website for human user's browsing): https://catalog-next.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps-next.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/token (EDC token URL); https://daps-next.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/certs (EDC JWKS URL)
* Logging House (technical endpoint for  connector configuration): https://clearing-next.mobility-dataspace.eu

The full overview of current versions and release notes can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Version-overview)