## Dashboard

When the MDS EDC UI is opened, the dashboard first appears with information about the connector. All further steps start from here. The dashboard contains a lot of useful information about your connector, from the number of assets up to the connector endpoint or information about the DAPS to which the connector is connected.

![image](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9acb7a21-d468-4c12-bf48-b4bd9ed60fa9)

## Offer data

To offer data you need to define the data asset first. Open the `Assets` tab and click on `Create asset`.

![300753003-60db7674-256e-4dbb-94fe-20272e1b8232](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/0eec5cc7-609d-48ce-9025-c5dbae23f139)

Describe your meta-data. As general information you can set e.g.:
- Name: The name of your data.
- Description: A more detailed description of your data offering.
- Keywords: To describe the data offering with keywords and make it searchable inside Broker. Press 'Enter' after each keyword.
- Content Type: Content type of your offer, e.g. 'text/plain'.
- Version: Version of your offer.
- Language: The inherent language of your data.

The complete list of the MDS asset attributes with explanations and examples please find [[here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes)]().

![Screenshot 2024-01-30 104126](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/79134e04-fee4-4ec6-888a-d888dfc8caa0)

The Mobility Data Space uses a specific ontology for description of additional mobility related metadata attributes. You need to select at least a suitable data category at 'Advanced Information':
- Data Category (mandatory)
- Data Subcategory
- Transport Mode
- Data Model
- Geo Reference Method

![Screenshot 2024-01-30 104430](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/c99eba3b-07b1-42e6-8436-6291aa178909)

Define the data source of the asset you want to offer. In addition to the required fields, you can also input parameterization for the URL or method, add query params, add additional required headers or add an API authentication mechanism. Clicking on the `Create` button will create the asset.

![300757511-9add2a27-4a77-454c-91c5-bab456a03a5f](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/90836db1-e1f1-4fdd-aaa5-b2b8d37900ab)

Congratulations! You have just defined your first MDS asset!

![300760045-6e403b5b-ab1c-4edf-9fe5-80d0e24129d2](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/0da6fab0-0d61-4ed8-b3e9-1c8034980c67)

By clicking on the asset you created, you can see the details of the asset and can also delete it again, if it has not been used in a contract.

![Screenshot 2024-01-30 105613](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d412d515-7cd4-48c2-b22a-36b304c5fef1)

If an offer for the created asset is to be published in the dataspace later, restrictions can be placed via policies on who should be able to see the offer or whether it should only be negotiable at a certain point in time. When a contract is later offered to the dataspace, assets are then linked to the policies. If such restrictions are intended, a policy must now be created that reflects these specific intended restrictions.

Click the `Policies` tab. The following policies are currently implemented and are either selectable when creating a new policy or already pre-defined:
- Connector-Restricted-Usage: Your data offer can be consumed only through connectors you whitelist in this policy.
- Time-Period-Restricted: Your data offer can be consumed within the given time range only.
- always-true: The policy does not need to be created and is already predefined. The data offer can be viewed by everyone and a contract can be negotiated at any time and the data can be transferred at any time.

Example of creating a Time-Period-Restricted policy for 2024:
![300766560-6c3a5db9-3594-4cd7-9ed6-b28a0c1d5843](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/731e7e71-1a55-4b6d-908c-62b07bfdf91e)

Create a contract offer using the `Contract Definitions` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s).

![300767246-50179f21-dc9a-4455-9ad4-6a5c39a61352](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/23f39ba4-a9c9-438e-97cc-a07275440ed0)

The data offering is now visible in the dataspace under the set conditions.

### To publish a data offer in the catalogue while ensuring it cannot be immediately consumed without prior agreement, follow this workaround:

Utilize the access policy to determine how the data offer can be accessed and viewed by others. Opt for the "always-true" policy to make the data offer visible to all members in the MDS.

To ensure that consumption requires prior negotiation and agreement, employ the "connector-restricted" policy as the contract policy. Specify your connector endpoint URL as the connector. This combination allows the data offer to be visible to all, but only your specified connector can successfully negotiate access to the data offer.

Should a request for consumption arise from another member, you'll need to create a new connector-restricted policy and link it with the existing asset. No additional asset creation is necessary in this process.


## Find data offers

The MDS Broker is the data catalog of the MDS, which displays the data offers provided by the members of the MDS via the Connector.
The MDS Broker crawls the connector known to it at regular intervals and displays its data offerings so that an overview of the data offerings can be obtained.

You can access the frontends of the differend MDS-environment Broker of the [MDS Test Catalog](https://catalog.test.mobility-dataspace.eu/) or [MDS Productive Catalog](https://catalog.mobility-dataspace.eu/) and browse all crawled resources. In the frontend you can also search for specific keywords, filter for various categories, change the sorting or switch between the standard tile view and a list view.

For sorting following options are available:
- Most Recent: Default setting. Sorts by date the offers were added to the Broker.
- By Title: Alphabetical sorting of offers by title.
- By Connector: Alphabetical sorting by Connector-Endpoint URL.
- By Popularity: Sorting by most clicked offers. The most clicked offers are at the top.

The following attributes of a data offer are searched through a search via the search-bar: Asset-ID, Asset-Title, Data-Category, Data-Subcategory, Description, Curator-Organisation-Name, Keywords, Connector Endpoint and Participant-ID.

![300769895-b6fb6253-1116-4995-ab4c-90a38daa5269](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/72508753-aa8b-4d9e-91f1-465b447c388a)

In addition to the data offers, the Broker also displays a status of the connector where the data offer was found. If a connector is displayed as offline it means that these data offers cannot be negotiated at the moment, because the connector behind the data offer is e.g. in maintenance or offline on purpose. After a grace period these data offers will not be displayed anymore. However, if the connector is back online these assets will be displayed again. When determining the status, the Broker refers to its crawling mechanism. If the Broker cannot crawl the connector it knows about for technical reasons e.g. due to the connector being offline, it passes this on as a status to the Broker-UI. 

The Broker crawling mechanism works like the catalog request between two connectors. The Broker, which itself builds upon a connector, queries the catalogs of the him known connectors and displays the data offers found.

Same page as list view:

![300771687-e83eef7a-e769-4875-9e92-f92f2665312c](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/07e40690-8bcf-4ecb-bbf3-2be5e61ee189)

By clicking on a data offering, you can see more information on the data offering and also see the Connector Endpoint, under which the connector offering the data is available to be contacted from your connector. This connector endpoint can later be used to search the other connector with your own connector and to do contract negotiations for data offers.

![300770230-f5ca8879-b998-494e-a2c1-288a8aa8ae3f](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/f147c39c-769c-4bb4-88ba-5d4591fa7070)

The data provider's policies linked to the data offer can also be viewed in the detail view. 

![policies](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9942e7ec-2214-47aa-9e14-d90128834ac7)

## Consume data

If a suitable offer has been found in the MDS Broker and the Connector Endpoint has been noted or the Connector Endpoint of another connector is already known, it can be entered in the Catalog tab of your own connector. This will search and list the other connector's offerings that your connector is allowed to see, given the limitations of the offerings.

![300773028-19cf00f9-7fde-4706-bc9f-5db2801d9579](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9f423b98-8182-4492-80d5-6927aad37c68)

Clicking on a data offer opens the detail window with more details about the offer. By clicking on the Negotiate button, the contract negotiation between the two connectors starts.

![300773478-a38b3732-5d66-4f5f-bc80-1898dbbddfd9](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/cb7a6469-59be-4b80-b3d6-531ad86518b6)

If the contract negotiation ends successfully with an agreement, the new contract will be visible in the Contracts tab. By clicking on the new contract and pressing the Transfer button, the actual data transfer can be started. Further information about the data sink where the transferred data should be stored need to be entered. 

For test purposes and only for public data you can use services like [Webhook](https://webhook.site/), which show all information from incoming HTTP requests.