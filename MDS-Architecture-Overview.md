# Architecture
![Architecture Overview](https://user-images.githubusercontent.com/91048868/173079801-34002bd5-8bae-41ac-8f13-f290cae10365.jpg "Architecture Overview")


# Environments
There are two separate environments of the Mobility Data Space. There is a test environment and a productive environment. As the name implies, the test environment is used to test new connectors and resources. If you implemented or installed a new connector, you should first test it in the test environment.

## Components in the test environment
* Catalog (website for human user's browsing): https://catalog.test.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps.test.mobility-dataspace.eu/token (EDC token URL), https://daps.test.mobility-dataspace.eu/jwks.json (EDC JWKS URL)
* Clearing House (technical endpoint for  connector configuration): https://clearing.test.mobility-dataspace.eu/messages/log (EDC Connector)

## Components in the productive environment
* Catalog (website for human user's browsing): https://catalog.mobility-dataspace.eu
* DAPS (technical endpoint for connector configuration): https://daps.mobility-dataspace.eu/token (EDC token URL), https://daps.mobility-dataspace.eu/jwks.json (EDC JWKS URL)
* Clearing House (technical endpoint for connector configuration): https://clearing.mobility-dataspace.eu/messages/log (EDC Connector)

The full overview of current and planned MDS components can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Current-and-planned-MDS-components-versions)