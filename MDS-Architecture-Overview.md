# Architecture
![Architecture Overview](https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/5056682e-b419-49cf-b084-826cead75085)

# Environments
There are two separate environments of the Mobility Data Space. There is a test environment and a productive environment. As the name implies, the test environment is used to test new connectors and resources. If you implemented or installed a new connector, you should first test it in the test environment.

## Components in the test environment
* Catalog (website for human user's browsing): https://catalog-next.test.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps-next.test.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/token (EDC token URL); https://daps-next.test.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/certs (EDC JWKS URL)
* Clearing House (technical endpoint for  connector configuration): https://clearing-next.test.mobility-dataspace.eu

## Components in the productive environment
* Catalog (website for human user's browsing): https://catalog-next.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps-next.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/token (EDC token URL); https://daps-next.mobility-dataspace.eu/realms/DAPS/protocol/openid-connect/certs (EDC JWKS URL)
* Clearing House (technical endpoint for  connector configuration): https://clearing-next.mobility-dataspace.eu

The full overview of current versions and release notes can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Version-overview)