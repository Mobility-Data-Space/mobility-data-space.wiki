In this Best Practice Example we will retrieve traffic jam messages in json format from this [REST API endpoint](https://api.hamburg.de/datasets/v1/verkehrslage/collections/verkehrslage).

## Data Offering

Define General and advanced information for your offer as described [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-exchange-within-the-community#offer-data)

Additionally you can list in the field `Description` parameters which should be used on the consumer side. For the link to a documentaion please use the field `Endpoint Documentation`.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/0e2cec5e-4029-4c3a-bb82-2bee67b122fb width=600>

In the `Datasource Information` part enable the Method parametrization, Path parametrization and Query Param parametrization and set the base URL (e.g. https://api.hamburg.de.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/fd079cfc-b102-42eb-8d2b-a96ab2b53a04 width=600>

Press `Create` to create an offer. Then create a Contract offer as described [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Data-exchange-within-the-community#offer-data). In a short time you will see this offer in the Catalog.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/99f1c593-94e8-496c-97df-e4e3c91c076b width=400>

## Data Consumption

Find and negotiate the contract offer as described [here](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/3.-Step-(Offering-&-Consuming-data)#data-consumption). Then Go to `Contracts` and press the button `Transfer`.<br>

Enter a destination endpoint of your backend. In this example we will simulate the backend using a webhook endpoint.<br>
<br>
<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/66c9f7e4-c4f1-4e07-8f88-16d8166f738c width=600>

Press `Show Http Datasourse Parameterization Fields`<br> Define the custom subpath (as part of the URL between the first slash and the question mark) and query parameters. Then press `Transfer`.
<br><br>
<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/273dc6ba-f672-42e2-a66e-1a6ba37153cd width=600>

You will see the results on the webhook site. Only messages with "zustandsklasse=dicht" should be transferred.
<br><br>
<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/a50bdfdb-1fb0-4e03-a087-8bcea7316637 width=600>