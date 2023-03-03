# Data offering

1. To offer data you need to define the data asset first. Open the `Assets` tab and click on `Create asset` 

<img src="https://user-images.githubusercontent.com/91048868/220877676-23649b3b-a1df-44aa-bc44-087ec3c5094b.jpg" width=800>

2. Describe your meta-data. As general information you can set
     *   Name: The name of your data
     *   Description: A more detailed description of your data offering
     *   Keywords: To describe the data offering with keywords and make it searchable inside Broker. Press 'Enter' after each keyword.
     *   Content Type: Content type of your offer, e.g. 'text/plain'.
     *   Version: Version of your offer.
     *   Language: The inherent language of your data

**Please be aware that this information is accurate and complete. These fields represent your offer in the MDS Catalog (Broker).**

<img src="https://user-images.githubusercontent.com/91048868/220879610-62c68daf-9083-4503-81a2-64b16364ba21.jpg" width=800>

3. The Mobility Data Space uses the [MDS Ontology](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Ontology) for description of additional mobility related metadata attributes. You need to select at least a suitable data category at 'Advanced information' chapter
    *    Data Category (mandatory, enumeration)
    *    Data Subcategory (optional, enumeration)
    *    Transport Mode (optional, enumeration)
    *    Data Model (optional, free string)
    *    Geo Reference Method (optional, free string)

<img src="https://user-images.githubusercontent.com/91048868/220881219-894cf275-7d87-417a-9efd-a8e3b859380e.jpg" width=800>

4. Define a data source you want to offer. You can use a REST-API with different authentication types (none, basic auth or API key)

<img src="https://user-images.githubusercontent.com/91048868/220882894-10b3ad15-d938-45f5-b404-844020bfecc1.jpg" width=800>

5. Define metadata for this data source. You can set
     *   Publisher (as URL): The publisher of the data you are offering
     *   License (as URL): Terms under which your data shall be processed (e.g. https://creativecommons.org/licenses/by/4.0)
     *   Endpoint documentation with description of your data (as URL)
<br> and then press `Create`

<img src="https://user-images.githubusercontent.com/91048868/220883931-f82e3cb7-fad1-406e-b266-2d93e0fda78a.jpg" width=800>

Congratulations! You have just defined your first MDS asset!

<img src="https://user-images.githubusercontent.com/91048868/220886168-fbb16ca9-84dd-43f6-9d58-45afe0dbdb98.jpg" width=800>

6. Create a new usage policy pattern or select an already existing one using the `Policies` tab. The following usage policies are currently implemented:
     *   Connector restricted usage: Your data offer can be consumed only through connectors you have whitelisted. Be aware that the Connector ID usually equals your Connectors base URL (e.g. https://my-connector.com)
     *   Time period restricted: Your data offer can be consumed within the given time range only.
     *   Always free: free access.

<img src="https://user-images.githubusercontent.com/91048868/220887767-15e77dad-e199-41f2-b963-0d41e0b99dba.jpg" width=800>

<img src="https://user-images.githubusercontent.com/91048868/220887860-cc820b1c-8fe8-44e7-b82f-54d0b51fb039.jpg" width=800>

7. Create a contract offer using the `Contract Definitions` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s).

<img src="https://user-images.githubusercontent.com/91048868/220903137-d449af98-35db-4633-8cd0-1a37a1ca3e97.jpg" width=800>

<img src="https://user-images.githubusercontent.com/91048868/220903927-00e947a3-4ba6-47ec-9d25-d39756fa3706.jpg" width=800>

8. Great! Now your asset will be visible in the MDS Catalog (Broker). Use your asset name or keywords for search.

<img src="https://user-images.githubusercontent.com/91048868/220903589-5dbe8509-8c46-4ebf-b728-904d848cfc4a.jpg" width=800>
  
# Data consumption

1. You can access the frontend of the [MDS Test Catalog](https://catalog.test.mobility-dataspace.eu/) or [MDS Productive Catalog](https://catalog.mobility-dataspace.eu/) and browse all registered resources. If you find a data resource to be consumed, copy the base path of the `Original ID` e.g. `https://connector.host.com`, and append `/api/v1/ids/data` (default EDC catalog request path). **Be aware that data providers or Connector-as-a-Service provider could add path mappings for routing which must be added too, e.g., `https://connector-mds-test-001.prod-sovity.azure.sovity.io/control/api/v1/ids/data` ([...]/control/[...]).**

In case you find a connector (`Connectors` tab of the MDS Catalog) from which you want to request data, you can use the Access URL directly (should already end with /api/v1/ids) which contains aforementioned custom path mapping. You simply would need to append `/data`.

2. Go to <kbd>Catalog Browser</kbd> at the Frontend of the MDS EDC version and enter the URL of the Connector, whose data shall be requested, in the field `Connector IDs`. Be aware to use the access URL endpoint which ends on `/api/ids/data` (e.g. `https://connector-mds-test-001.prod-sovity.azure.sovity.io/control/api/v1/ids/data`). Press <kbd>Enter</kbd>. You will see all avaialable offers of the requsted connector.

<img src="https://user-images.githubusercontent.com/91048868/222128978-8daea7f3-e4e7-4a6c-842a-1b740626348e.jpg" alt="Request offered data from a Connector" width=800>

3. Select a desired resource and if you want to consume it click the button <kbd>Negotiate</kbd>.

<img src="https://user-images.githubusercontent.com/91048868/222130709-716e1d70-3448-4a4d-a224-2c2f57378fde.jpg" alt="Select a data offering" width=800>

If an access policy of the resource allows to consume it, you will see the message `Negotiation is sussessful`. It means that you now have a contract with the provider, which is visible under `Contracts`.

4. Go to <kbd>Conracts</kbd> and press the button <kbd>Transfer</kbd>

<img src="https://user-images.githubusercontent.com/91048868/222132798-96df4692-f2aa-4bf7-9662-5d7b0cbe8e90.jpg" alt="Transfer" height=400>

5.  Enter a destination endpoint of your backend and press <kbd>Start transfer</kbd>.

<img src="https://user-images.githubusercontent.com/91048868/222138773-9e5b4166-8135-4d96-a78d-d6a1f1ec636c.jpg" alt="Start Transfer" height=400>

For test purposes and only for public data you can use services like [Webhook](https://webhook.site) who show all information from HTTP requests.