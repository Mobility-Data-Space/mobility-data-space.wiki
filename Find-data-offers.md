### Overview

The MDS Broker is the data catalogue of the MDS, which displays the data offers provided by the members of the MDS via the Connector.
The MDS Broker crawls the connectors known to it at regular intervals and displays its data offerings so that an overview of the data offerings can be obtained.

**Important:** The catalogue is only accessible for users, which are logged in the MDS Portal. 

As MDS Portal user you can access two catalogues in the different MDS-environments: the MDS Productive Catalogue the MDS Test Catalogue and browse all crawled resources. 

![catalogue](https://github.com/user-attachments/assets/2a4ee308-8fac-42ad-85ca-e7439a4d2402)

### Search and filter options

In the frontend you can also search for specific keywords, filter for various categories, change the sorting or switch between the standard tile view and a list view.

For sorting following options are available:
- Most Recent: Default setting. Sorts by date the offers were added to the Broker.
- By Title: Alphabetical sorting of offers by title.
- By Connector: Alphabetical sorting by Connector-Endpoint URL.
- By Popularity: Sorting by most clicked offers. The most clicked offers are at the top.

For filtering following options are available:
- Data offer type: you can distinguish between standard offer (available) and data offer on request.

The following attributes of a data offer are searched through a search via the search-bar: Asset-ID, Asset-Title, Data-Category, Data-Subcategory, Description, Curator-Organisation-Name, Keywords, Connector Endpoint and Participant-ID.

![broker](https://github.com/user-attachments/assets/89a0a306-e6a6-4d02-89cb-1bc56c8d3c7d)

### Connector online status

In addition to the data offers, the Broker also displays a status of the connector where the data offer was found. If a connector is displayed as offline it means that these data offers cannot be negotiated at the moment, because the connector behind the data offer is e.g. in maintenance or offline on purpose. After a grace period these data offers will not be displayed anymore. However, if the connector is back online these assets will be displayed again. When determining the status, the Broker refers to its crawling mechanism. If the Broker cannot crawl the connector it knows about for technical reasons e.g. due to the connector being offline, it passes this on as a status to the Broker-UI. 

The Broker crawling mechanism works like the catalogue request between two connectors. The Broker, which itself builds upon a connector, queries the catalogs of the him known connectors and displays the data offers found.

Same page as list view:

![300771687-e83eef7a-e769-4875-9e92-f92f2665312c](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/07e40690-8bcf-4ecb-bbf3-2be5e61ee189)

### Data offers

By clicking on a data offer, you can see more information on the data offer and also see the Connector Endpoint, under which the connector offering the data is available to be contacted from your connector. This connector endpoint can later be used to search the other connector with your own connector and to do contract negotiations for data offers.

![300770230-f5ca8879-b998-494e-a2c1-288a8aa8ae3f](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/f147c39c-769c-4bb4-88ba-5d4591fa7070)

### Permanent links of data offers

Each data offer has a unique URL and can be shared. Just use the the "share" icon top right to copy the offer URL.

![permalink](https://github.com/user-attachments/assets/65a1396c-dd7d-4142-9868-68c8b9087de0)

### Policies in the data offers

The data provider's policies linked to the data offer can also be viewed in the detail view. 

![policies](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9942e7ec-2214-47aa-9e14-d90128834ac7)