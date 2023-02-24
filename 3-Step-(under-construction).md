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
TBD