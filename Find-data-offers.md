### Overview

The MDS has a data catalogue, which displays the data offers provided by the members of the MDS via the Connector.
The MDS data catalogue crawls the connectors known to it at regular intervals and displays its data offerings so that an overview of the data offerings can be obtained.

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

The Broker crawling mechanism works like the catalogue request between two connectors. The Broker, which itself builds upon a connector, queries the catalogs of the him known connectors and displays the data offers found.

Same page as list view:

![broker2](https://github.com/user-attachments/assets/aa27c136-b2e1-4fb2-b3ad-86cf6acd2386)

### Data offers

By clicking on a data offer, you can see more information on the data offer and also see the Connector Endpoint, under which the connector offering the data is available to be contacted from your connector. This connector endpoint can later be used to search the other connector with your own connector and to do contract negotiations for data offers.

![broker3](https://github.com/user-attachments/assets/d67cafbf-68df-4cd4-b3bf-855b5d477c48)

### Permanent links of data offers

Each data offer has a unique URL and can be shared. Just use the the "share" icon top right to copy the offer URL.

![broker4](https://github.com/user-attachments/assets/a5aea5a7-b154-4ae8-8965-07e93b0e3ec1)

### Policies in the data offers

The data provider's policies linked to the data offer can also be viewed in the detail view. 

![broker5](https://github.com/user-attachments/assets/c316549e-7d4e-41aa-95b7-cd2870132968)

For unrestricted data offers with an 'always true' policy, the description may vary depending on whether the offer was published via the UI or the backend. See the example below:

![Always true](https://github.com/user-attachments/assets/1f856537-3446-45c3-b043-077e433c6bcc)

![Unrestricted](https://github.com/user-attachments/assets/d0b9f1cb-0a9b-47bb-982c-2d1a5f77539d)
