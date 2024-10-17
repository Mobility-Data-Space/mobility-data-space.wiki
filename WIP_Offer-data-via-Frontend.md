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



