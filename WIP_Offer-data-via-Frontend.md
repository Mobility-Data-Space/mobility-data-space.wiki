## Dashboard

First you will see the Connector's dashboard. The dashboard provides an overview of the Connector's performance as well as to properties such as the Connector ID or Endpoint. The dashboard contains a lot of useful information about your Connector, from the number of assets up to the Connector endpoint or information about the DAPS to which the Connector is connected. The navigation bar on the left part of the Connector UI gives you direct access to certain functions of the Connector, like the Catalog Browser or the Transfer History.

<img width="1075" alt="Bild9" src="https://github.com/user-attachments/assets/5aa29489-d148-44cf-9b33-1a1fc56da294">

## Data offer types

### Standard data offer (with data source)
Generally if you want to offer data via the MDS you should directly define a data source for this offer (e.g. your backend-API).

### Data offer in request (without data source)
To make it easier for new participants to get started within mds and to save unnecessary costs for unused data pipelines the MDS invented another data  data type called **data offer on request** which allowed to add data source to an asset at a later date.
**Data offer on request** also differs from the standard data offers in that it has a slightly different icon in the catalog browser and in the assets overview. It is therefore clear to both the provider and the consumer that the asset is offered on request. The consumer of a **data offer on request** should contact the provider using the contact mask in order to access the real data source.
The provider can easily transform a **data offer on request** in the standard data offer adiing the data source and descriptive metadata and vice versa.

![dor1](https://github.com/user-attachments/assets/6a0a5c68-d154-471c-8800-5510502e9b17)

## Data offer creation 

### General information

Generally you have two alternatives for the data offer creation. You can separately create an asset, a policy and then a data offer which combines both ore you can use the data offer wizard to create all necessary components in a flow. The wizard provides you the choice of how the asset should be published in the data space. As soon as everything is filled in and the `Publish` button is pressed, a contract definition is created that publishes the asset in the data space under the specified policies. 

**Note:** Data offer on request can be created with data offer wizard only.

### Data offer wizard

To create a data offer on request please select `On Request (without data source)`. The following fields must be filled in: "Contact E-Mail", "Preferred Mail Subject", "Title", "Description" (in some UI versions falsely labeled as "Reference files description"), "Data category". 

To create a standard data offer please select `Available (with data source)`. To use more metadata fields please select `Show advanced fields`. Explanations about meaning of metadata fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes).

At the end of the data offer creation process you can select a publishing option. If you select `publish unrestricted` the offer will be published with "Free use" policy (visible and available for all MDS participants). Otherwise you can select `publish restricted` and then you can choose policy you want to have or combine different restrictive policies. More information about policies can be found [here]( https://github.com/Mobility-Data-Space/mobility-data-space/wiki/WIP_Offer-data-via-Frontend#create-a-policy). If you select `Create asset only` the asset will be created, but data offer not, therefore youe asset will be not visible in the MDS catalogue or from a consumer connector. 

**Note:** The data offer creation wizard always creates a same policy for the visibility and the availability of the offer. If you want to use different policies for the visibility and availability of the offer please use the flow described below.

###  Create an asset

Open the `Assets` tab and click on `Create asset`.

![300753003-60db7674-256e-4dbb-94fe-20272e1b8232](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/0eec5cc7-609d-48ce-9025-c5dbae23f139)

Describe your meta-data. As general information you can set e.g.:
- Name: The name of your data.
- Description: A more detailed description of your data offering.
- Keywords: To describe the data offering with keywords and make it searchable inside Broker. Press 'Enter' after each keyword.
- Content Type: Content type of your offer, e.g. 'text/plain'.
- Version: Version of your offer.
- Language: The inherent language of your data.

The complete list of the MDS asset attributes with explanations and examples please find [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes).

![Screenshot 2024-01-30 104126](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/79134e04-fee4-4ec6-888a-d888dfc8caa0)

The Mobility Data Space uses a specific [ontology](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Ontology) for the description of additional mobility related metadata attributes. You need to select at least a suitable data category at 'Advanced Information'.

![Screenshot 2024-01-30 104430](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/c99eba3b-07b1-42e6-8436-6291aa178909)

Define the data source of the asset you want to offer. In addition to the required fields, you can also input parameterization for the URL or method, add query params, add additional required headers or add an API authentication mechanism. Clicking on the `Create` button will create the asset.

![300757511-9add2a27-4a77-454c-91c5-bab456a03a5f](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/90836db1-e1f1-4fdd-aaa5-b2b8d37900ab)

Congratulations! You have just defined your first MDS asset!

![300760045-6e403b5b-ab1c-4edf-9fe5-80d0e24129d2](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/0da6fab0-0d61-4ed8-b3e9-1c8034980c67)

By clicking on the asset you created, you can see the details of the asset and can also delete it again, if it has not been used in a contract.

![Screenshot 2024-01-30 105613](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/d412d515-7cd4-48c2-b22a-36b304c5fef1)

**Important note:** You are also able to edit asset metadata. However, this feature is not intended for complete rewriting of the data offer, but for small modifications, typo corrections and so on. If you want to change essential parts of the data offer description please create a new asset. 

### Create a policy

If an offer for the created asset is to be published in the dataspace later, restrictions can be placed via policies on who should be able to see the offer or whether it should only be negotiable at a certain point in time. When a contract is later offered to the dataspace, assets are then linked to the policies. If such restrictions are intended, a policy must now be created that reflects these specific intended restrictions.

Click the `Policies` tab. The following policies are currently implemented and are either selectable when creating a new policy or already pre-defined:
- Connector-Restricted-Usage: Your data offer can be consumed only through Connectors you whitelist in this policy.
- Time-Period-Restricted: Your data offer can be consumed within the given time range only.
- always-true: This policy does not need to be created and is already predefined. The data offer can be viewed by everyone and a contract can be negotiated at any time and the data can be transferred at any time.

Example of creating a Time-Period-Restricted policy for 2024:
![300766560-6c3a5db9-3594-4cd7-9ed6-b28a0c1d5843](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/731e7e71-1a55-4b6d-908c-62b07bfdf91e)

### Create a data offer

Create a data offer using the `Data Offer` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s). Hier you are able to choose different policies for visibility and availability of the offer.

![300767246-50179f21-dc9a-4455-9ad4-6a5c39a61352](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/23f39ba4-a9c9-438e-97cc-a07275440ed0)

The data offering is now visible in the dataspace, if chosen policies allow this.

## Offer data via Frontend using parametrization 

Define General and advanced information for your offer as described above.

Additionally you can list in the field `Description` parameters which should be used on the consumer side. For the link to a documentaion please use the field `Endpoint Documentation`.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/0e2cec5e-4029-4c3a-bb82-2bee67b122fb width=600>

In the `Datasource Information` part enable the Method parameterization, Path parameterization and Query Param parameterization and set the base URL (e.g. https://api.hamburg.de)

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/fd079cfc-b102-42eb-8d2b-a96ab2b53a04 width=600>

Press `Create` to create an offer. Then create a Contract offer as described above. In a short time you will see this offer in the Catalog.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/99f1c593-94e8-496c-97df-e4e3c91c076b width=400>

You can use both the data offer wizard and separated flow (as described above) to create a parametrized data offer. 