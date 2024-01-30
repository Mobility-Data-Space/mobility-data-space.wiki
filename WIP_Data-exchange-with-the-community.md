## Offer data

To offer data you need to define the data asset first. Open the `Assets` tab and click on `Create asset`.

![1](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/60db7674-256e-4dbb-94fe-20272e1b8232)

Describe your meta-data. As general information you can set e.g.:
- Name: The name of your data.
- Description: A more detailed description of your data offering.
- Keywords: To describe the data offering with keywords and make it searchable inside Broker. Press 'Enter' after each keyword.
- Content Type: Content type of your offer, e.g. 'text/plain'.
- Version: Version of your offer.
- Language: The inherent language of your data.

![Screenshot 2024-01-30 104126](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/79134e04-fee4-4ec6-888a-d888dfc8caa0)

The Mobility Data Space uses a specific ontology for description of additional mobility related metadata attributes. You need to select at least a suitable data category at 'Advanced Information':
- Data Category (mandatory)
- Data Subcategory
- Transport Mode
- Data Model
- Geo Reference Method

![Screenshot 2024-01-30 104430](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/c99eba3b-07b1-42e6-8436-6291aa178909)

Define the data source of the asset you want to offer. In addition to the required fields, you can also input parameterization for the URL or method, add query params, add additional required headers or add an API authentication mechanism.

![Screenshot 2024-01-30 105004](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9add2a27-4a77-454c-91c5-bab456a03a5f)

Congratulations! You have just defined your first MDS asset!

![Screenshot 2024-01-30 105505](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6e403b5b-ab1c-4edf-9fe5-80d0e24129d2)

By clicking on the asset you created, you can see the details of the asset and can also delete it again, if it has not been used in a contract.

![Screenshot 2024-01-30 105613](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d412d515-7cd4-48c2-b22a-36b304c5fef1)

If an offer for the created asset is to be published in the dataspace later, restrictions can be placed via policies on who should be able to see the offer or whether it should only be negotiable at a certain point in time. When a contract is later offered to the dataspace, assets are then linked to the policies. If such restrictions are intended, a policy must now be created that reflects these specific intended restrictions.

Click the `Policies` tab. The following policies are currently implemented and are either selectable when creating a new policy or already pre-defined:
- Connector-Restricted-Usage: Your data offer can be consumed only through connectors you whitelist in this policy.
- Time-Period-Restricted: Your data offer can be consumed within the given time range only.
- always-true: The policy does not need to be created and is already predefined. The data offer can be viewed by everyone and a contract can be negotiated at any time and the data can be transferred at any time.

Example of creating a Time-Period-Restricted policy for 2024:
![Screenshot 2024-01-30 111117](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/6c3a5db9-3594-4cd7-9ed6-b28a0c1d5843)

Create a contract offer using the `Contract Definitions` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s).

<img src="https://user-images.githubusercontent.com/91048868/220903137-d449af98-35db-4633-8cd0-1a37a1ca3e97.jpg" width=800>

<img src="https://user-images.githubusercontent.com/91048868/220903927-00e947a3-4ba6-47ec-9d25-d39756fa3706.jpg" width=800>

## Find data offers

@sovity - u.a. Wo finde ich Datenangebote (Broker), wie komme ich dahin und was kann ich in der Suche eingeben (nach welchen Attributen sucht der Broker)?

## Consume data

@sovity - u.a. Wo finde ich die Connector Endpunkt ID, wie durchsuche ich einen Connector Catalog, wie kann ich die Policy einsehen, wie verhandel ich Verträge und wie funktioniert der Datentransfer? Was sind die Anforderungen an mein Backend für den Datentransfer?