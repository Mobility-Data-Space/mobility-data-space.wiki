# Data offering

1. To offer data you need to define the data asset first. Go to `Assets` and click on `Create asset` 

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

4. Define an external data source you want to offer. You can use a REST-API interface with different authentication types (none, basic auth or API key)

<img src="https://user-images.githubusercontent.com/91048868/220882894-10b3ad15-d938-45f5-b404-844020bfecc1.jpg" width=800>

5. Define metadata for this data source. You can set
     *   Publisher (as URL): The publisher of the data you are offering
     *   License (as URL): Terms under which your data shall be processed (e.g. https://creativecommons.org/licenses/by/4.0)
     *   Endpoint documentation with description of your data (as URL)
<br> and then press `Create`

<img src="https://user-images.githubusercontent.com/91048868/220883931-f82e3cb7-fad1-406e-b266-2d93e0fda78a.jpg" width=800>

Congratulations! You have just defined your first MDS asset!

<img src="https://user-images.githubusercontent.com/91048868/220886168-fbb16ca9-84dd-43f6-9d58-45afe0dbdb98.jpg" width=800>




    
# Data consumption