## Offer data via Frontend

When the MDS EDC UI is opened, the dashboard with information about the Connector is displayed. All further steps start from here. The dashboard contains a lot of useful information about your Connector, from the number of assets up to the Connector endpoint or information about the DAPS to which the Connector is connected.

![image](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/9acb7a21-d468-4c12-bf48-b4bd9ed60fa9)


To offer data you need to define the data asset first. Open the `Assets` tab and click on `Create asset`.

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

If an offer for the created asset is to be published in the dataspace later, restrictions can be placed via policies on who should be able to see the offer or whether it should only be negotiable at a certain point in time. When a contract is later offered to the dataspace, assets are then linked to the policies. If such restrictions are intended, a policy must now be created that reflects these specific intended restrictions.

Click the `Policies` tab. The following policies are currently implemented and are either selectable when creating a new policy or already pre-defined:
- Connector-Restricted-Usage: Your data offer can be consumed only through Connectors you whitelist in this policy.
- Time-Period-Restricted: Your data offer can be consumed within the given time range only.
- always-true: This policy does not need to be created and is already predefined. The data offer can be viewed by everyone and a contract can be negotiated at any time and the data can be transferred at any time.

Example of creating a Time-Period-Restricted policy for 2024:
![300766560-6c3a5db9-3594-4cd7-9ed6-b28a0c1d5843](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/731e7e71-1a55-4b6d-908c-62b07bfdf91e)

Create a contract offer using the `Contract Definitions` tab. Choose a unique ID for your contract offer and select already defined policies and data asset(s).

![300767246-50179f21-dc9a-4455-9ad4-6a5c39a61352](https://github.com/Mobility-Data-Space/mobility-data-space/assets/75306992/23f39ba4-a9c9-438e-97cc-a07275440ed0)

The data offering is now visible in the dataspace under the set conditions.

### To publish a data offer in the Catalogue while ensuring it cannot be immediately consumed without prior agreement, follow this workaround:

This process applies to commerical data offerings which are not available for immediate consumption by other members and only serve the purpose of advertising a data offering in the MDS in the data catalogue.

Please note, that you shall name a contact option in the asset description (e.g. e-mail address) so that other participants can get in touch with you.

Use the access policy to determine how the data offer can be viewed by others. Opt for the "always-true" policy to make the data offer visible to all members in the MDS.

To ensure that consumption requires prior negotiation and agreement, set the "connector-restricted" policy as the contract policy. Specify your own Connector endpoint URL as the Connector. This combination allows the data offer to be visible to all, however negotitation of this data offer is not possible and results in an error message.

Should you get a request for consumption (per contact option you mentioned in the offer description) from another member and you are agreed on commercial conditions, you'll need to create a new connector-restricted policy with the connector URL of this member and link it with the existing asset. No additional asset creation is necessary in this process.

## Offer data via Frontend using parametrization 

Define General and advanced information for your offer as described above.

Additionally you can list in the field `Description` parameters which should be used on the consumer side. For the link to a documentaion please use the field `Endpoint Documentation`.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/0e2cec5e-4029-4c3a-bb82-2bee67b122fb width=600>

In the `Datasource Information` part enable the Method parameterization, Path parameterization and Query Param parameterization and set the base URL (e.g. https://api.hamburg.de)

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/fd079cfc-b102-42eb-8d2b-a96ab2b53a04 width=600>

Press `Create` to create an offer. Then create a Contract offer as described above. In a short time you will see this offer in the Catalog.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/99f1c593-94e8-496c-97df-e4e3c91c076b width=400>

## Access to API

**For the CaaS** you need an access token to call your CaaS-API. Please contact your CaaS-Provider to get your client id, client secret and access token url of your CaaS. Then create the following auth script or you can download this template from [here](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api_authent_curl.sh).
<pre>
curl \
-d 'grant_type=client_credentials' \
-d 'client_id=[Please set your client id]' \
-d 'client_secret=[Please set your client secret]' \
'[Please set the access token url]'
</pre>

**For the On-premise Connector** you are able to configure your access yourself depending on authorization mechanism you are using.
 
## Offer data via API

Then you need to create a custom json request for the asset creation. Please use [this template](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/asset_creation_all_attributes.json) as template with all available attributes and just remove attributes you not needed.

Last but not least you need to send the json request to your API (in case of CaaS using the authorisation token from the auth script). You can just use [this python script](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api_request.py) as example or write your own script.
Note: use the endpoint POST `[Connector base url]/api/management/v3/assets` for asset creation.

Please use this [Postman collection](https://github.com/sovity/edc-extensions/blob/main/docs/api/postman_collection.json) as template to define customized policies and Contract Definitions. 

For the creation of a contract definition with multiple assets you can use [this template](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/contract_definition_with_multiple_assets.json). Note: use the endpoint POST `[Connector base url]/api/management/v2/contractdefinitions` for contract definition creation.

## Offer data via API using parametrization 

Please use [this template](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/asset_creation_param.json) as example. Don't forget to set your own base URL. 