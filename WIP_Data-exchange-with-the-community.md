## Offer data

1. To offer data you need to define the data asset first. Open the `Assets` tab and click on `Create asset`.

![1](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/60db7674-256e-4dbb-94fe-20272e1b8232)

2. Describe your meta-data. As general information you can set e.g.:
     *   Name: The name of your data.
     *   Description: A more detailed description of your data offering.
     *   Keywords: To describe the data offering with keywords and make it searchable inside Broker. Press 'Enter' after each keyword.
     *   Content Type: Content type of your offer, e.g. 'text/plain'.
     *   Version: Version of your offer.
     *   Language: The inherent language of your data.

![Screenshot 2024-01-30 104126](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/79134e04-fee4-4ec6-888a-d888dfc8caa0)

3. The Mobility Data Space uses a specific ontology for description of additional mobility related metadata attributes. You need to select at least a suitable data category at 'Advanced Information':
    *    Data Category (mandatory)
    *    Data Subcategory
    *    Transport Mode
    *    Data Model
    *    Geo Reference Method

![Screenshot 2024-01-30 104430](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/c99eba3b-07b1-42e6-8436-6291aa178909)

4. Define the data source of the asset you want to offer. In addition to the required fields, you can also input parameterization for the URL or method, add query params, add additional required headers or add an API authentication mechanism.

![Screenshot 2024-01-30 105004](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9add2a27-4a77-454c-91c5-bab456a03a5f)

Congratulations! You have just defined your first MDS asset!

![Screenshot 2024-01-30 105505](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6e403b5b-ab1c-4edf-9fe5-80d0e24129d2)

By clicking on the asset you created, you can see the details of the asset and can also delete it again, if it has not been used in a contract.

![Screenshot 2024-01-30 105613](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d412d515-7cd4-48c2-b22a-36b304c5fef1)

5. Create a new usage policy pattern or select an already existing one using the `Policies` tab. The following usage policies are currently implemented:
     *   Connector restricted usage: Your data offer can be consumed only through connectors you have whitelisted. Be aware that the Connector ID usually equals your Connectors base URL (e.g. https://my-connector.com)
     *   Time period restricted: Your data offer can be consumed within the given time range only.
     *   Always free: free access.

<img src="https://user-images.githubusercontent.com/91048868/220887767-15e77dad-e199-41f2-b963-0d41e0b99dba.jpg" width=800>

<img src="https://user-images.githubusercontent.com/91048868/220887860-cc820b1c-8fe8-44e7-b82f-54d0b51fb039.jpg" width=800>

6. Create a contract offer using the `Contract Definitions` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s).

<img src="https://user-images.githubusercontent.com/91048868/220903137-d449af98-35db-4633-8cd0-1a37a1ca3e97.jpg" width=800>

<img src="https://user-images.githubusercontent.com/91048868/220903927-00e947a3-4ba6-47ec-9d25-d39756fa3706.jpg" width=800>

## Find data offers

@sovity - u.a. Wo finde ich Datenangebote (Broker), wie komme ich dahin und was kann ich in der Suche eingeben (nach welchen Attributen sucht der Broker)?

## Consume data

@sovity - u.a. Wo finde ich die Connector Endpunkt ID, wie durchsuche ich einen Connector Catalog, wie kann ich die Policy einsehen, wie verhandel ich Verträge und wie funktioniert der Datentransfer? Was sind die Anforderungen an mein Backend für den Datentransfer?