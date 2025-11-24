## Data offer types

### Data offer on request (without data source)
To make it easier for new participants to get started within the MDS and to save unnecessary costs for unused data pipelines the MDS invented a data  offer type called **data offer on request** which allowed to add data source to an asset at a later date.
**Data offer on request** also differs from the standard data offers in that it has a slightly different icon in the catalog browser and in the assets overview. 

<img width="952" height="389" alt="{FDFE1FC0-5235-43E6-9D00-D0991D3D9BEA}" src="https://github.com/user-attachments/assets/4e491522-d1c7-46f8-829b-e95ad0581bca" />


The filter functionality is also implemented in the catalog. It is therefore clear to both the provider and the consumer that the asset is offered on request. The consumer of a **data offer on request** should contact the provider using the contact mask in order to access the real data source.
The provider can easily transform a **data offer on request** in the standard data offer adiing the data source and descriptive metadata and vice versa.

### REST-API Endpoint

You provide data to the connector using your backend.

### Amazon S3

You provide data to the connector using your Amazon S3 Bucket.

### Azure Blob Storage

You provide data to the connector using your Azure Blob Storage.

### Kafka

Your connector allows your Kafka cluster to stream data to a consumer Kafka client.

## Data offer creation 

### Data offer wizard

To create a data offer on request please select `On Request (without data source)`. The following fields must be filled in: "Contact E-Mail", "Preferred Mail Subject", "Title", "Description", Data category". 

![dor1](https://github.com/user-attachments/assets/6a0a5c68-d154-471c-8800-5510502e9b17)

To create a standard data offer please select `Available (with data source)`.  The following fields must be filled in: "Method", "URL", "Title", "Description" (in some UI versions falsely labeled as "Reference files description"), "Data category".To use more metadata fields please select `Show advanced fields`. Explanations about meaning of metadata fields can be found [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Asset-Attributes).

At the end of the data offer creation process you can select a publishing option. If you select `publish unrestricted` the offer will be published with "Free use" policy (visible and available for all MDS participants). Otherwise you can select `publish restricted` and then you can choose policy you want to have or combine different restrictive policies. More information about policies can be found [here]( https://github.com/Mobility-Data-Space/mobility-data-space/wiki/WIP_Offer-data-via-Frontend#create-a-policy). If you select `Create asset only` the asset will be created, but data offer will not. As a result, your asset will not be visible in the MDS catalogue or for a consumer connector. 

**Note:** The data offer creation wizard always creates a same policy for the visibility and the availability of the offer. If you want to use different policies for the visibility and availability of the offer please use the flow described [above](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data-via-Frontend#create-a-policy).

### Editing of data offers and assets

By clicking on the asset you created, you can see the details of the asset and can also edit or delete it, if it has not been used in a contract.

![edit](https://github.com/user-attachments/assets/6469fd3f-16e2-4329-b1bf-54f25c511816)

You also have a possibility to transform the data offer of request into the standard data offer and vice versa.

![edit2](https://github.com/user-attachments/assets/474ca43b-9111-4f27-9804-eb7b1354e848)

**Important note:** It is allowed to use the editing feature for small metadata modifications like typo corrections and insignificant additions. You can also change a data source if needed (please don't forget to update the endpoint documentation field if applicable).

The editing feature is not intended for complete changes of the data offer. If you are going to change the data offer or essential parts of the data offer description please create a new asset. 

### Commercial data offer

You can use the data offer on request as placeholder for the commercial data offer.

If you receive a request for this offer (per contact e-mail you mentioned in your data offer of request) from another MDS member and agree on the commercial terms, you can then create a standard data offer with a data source and a connector-restricted policy, using that member's MDS connector ID. For each additional request from other members, you should create a new connector-restricted policy and link it to the existing asset.

## Offer data via Frontend using parametrization 

Define General and advanced information for your offer as described above.

Additionally you can list in the field `Description` parameters which should be used on the consumer side. For the link to a documentaion please use the field `Endpoint Documentation`.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/0e2cec5e-4029-4c3a-bb82-2bee67b122fb width=600>

In the `Datasource Information` part enable the Method parameterization, Path parameterization and Query Param parameterization and set the base URL (e.g. https://api.hamburg.de)

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/fd079cfc-b102-42eb-8d2b-a96ab2b53a04 width=600>

Press `Create` to create an offer. Then create a Contract offer as described above. In a short time you will see this offer in the Catalog.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/99f1c593-94e8-496c-97df-e4e3c91c076b width=400>

You can use both the data offer wizard and separated flow (as described above) to create a parametrized data offer. 