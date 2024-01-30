## Dashboard

When the MDS EDC UI is opened, the dashboard first appears with information about the connector. All further steps start from here. The dashboard contains a lot of useful information about your connector, from the number of assets up to the connector endpoint or information about the DAPS to which the connector is connected.

![Screenshot 2024-01-30 113928](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/b0b4ce19-84c5-49ce-9465-ec46b18c8c5c)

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

![Screenshot 2024-01-30 111353](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/50179f21-dc9a-4455-9ad4-6a5c39a61352)

The data offering is now visible in the dataspace under the set conditions.

## Find data offers

The MDS Broker is the data catalog of the MDS, which displays the data offers provided by the members of the MDS via the Connector.
The MDS Broker crawls the connector known to it at regular intervals and displays its data offerings so that an overview of the data offerings can be obtained.

You can access the frontends of the differend MDS-environment Broker of the [MDS Dev Catalog](https://catalog.dev.mobility-dataspace.eu/), [MDS Test Catalog](https://catalog.test.mobility-dataspace.eu/) or [MDS Productive Catalog](https://catalog.mobility-dataspace.eu/) and browse all crawled resources. In the frontend you can also search for specific keywords, filter for various categories or switch between the standard tile view and a list view.

![Screenshot 2024-01-30 112138](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/b6fb6253-1116-4995-ab4c-90a38daa5269)

Same page as list view:

![Screenshot 2024-01-30 112626](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/e83eef7a-e769-4875-9e92-f92f2665312c)

By clicking on a data offering, you can see more information on the data offering and also see the Connector Endpoint, under which the connector offering the data is available to be contacted from your connector. This connector endpoint can later be used to search the other connector with your own connector and to do contract negotiations for data offers.

![Screenshot 2024-01-30 112225](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/f5ca8879-b998-494e-a2c1-288a8aa8ae3f)


## Consume data

If a suitable offer has been found in the MDS Broker and the Connector Endpoint has been noted or the Connector Endpoint of another connector is already known, it can be entered in the Catalog tab of your own connector. This will search and list the other connector's offerings that your connector is allowed to see, given the limitations of the offerings.

![Screenshot 2024-01-30 113032](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/19cf00f9-7fde-4706-bc9f-5db2801d9579)

Clicking on a data offer opens the detail window with more details about the offer. By clicking on the Negotiate button, the contract negotiation between the two connectors starts.

![Screenshot 2024-01-30 113201](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/a38b3732-5d66-4f5f-bc80-1898dbbddfd9)

If the contract negotiation ends successfully with an agreement, the new contract will be visible in the Contracts tab. By clicking on the new contract and pressing the Transfer button, the actual data transfer can be started. Further information about the data sink where the transferred data should be stored need to be entered. 

For test purposes and only for public data you can use services like [Webhook](https://webhook.site/), which show all information from incoming HTTP requests.