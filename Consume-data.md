## Consume data via Frontend

### Contract negotiation

When you have the Connector Endpoint of the providing Connector to crawl, click on the tab Catalog Browser and enter the endpoint URL into the "Connector Endpoint" search bar. Your Connector will automatically show you all available offerings of the other Connector, which this Connector is entitled to show by the offerings access policy.

![consume1](https://github.com/user-attachments/assets/a8f0b680-45c9-4c5b-aa9e-56e44d1ad513)

You can also connect to multiple providing Connectors at once by entering multiple Connector endpoints and seperating them in the search bar via a comma.

The information symbol in the "Connector Endpoint"-search bar provides basic information on the status of the connection process to the entered providing Connectors as well as potential error messages.

It is also important to understand that the consumer sees the assets offered by the provider directly in their catalog browser and not the contract offers. The details of the contract offers for an asset and their policies attached become visible when clicking on an asset. This logic is exactly the opposite of the providing area, as the individual contract definitions are displayed in the Contract Definitions area at the provider directly.

Clicking on a data offer opens the detail window with more details about the offer. If there are several different Contract-Offers for the offered Asset which may have different policies attached, several Contract-Offers will be displayed in the detail-view. The appropriate data offering can then be selected based on the set policies.

Click `Negotiate` to start a contract negotiation for the desired data offer. 

![consume2](https://github.com/user-attachments/assets/f0340587-fdcd-41d1-8582-9fcb3cfbed21)

When clicking `Negotiate` You will see a prompt asking you to accept the standard license and policies that come with the contract offer.

![consume3](https://github.com/user-attachments/assets/4d332c06-08a6-4224-8662-db8c5e8f8669)

If you haven’t done so already, take a moment to review the  "Standard License" and "Policy" sections in the contract offer. Click anywhere on the screen to go back to the contract offer. Once you’ve reviewed everything, click on the checkbox that says  "I agree to the Data Offer Terms & Conditions". After you’ve checked the box, click on the `Confirm `button.

As soon as the contract negotiation ends successfully with an agreement, the new contract will be visible in the Contracts tab.

### Data transfer

By clicking on the new contract and pressing the Transfer button, the actual data transfer can be started. Further information about the data sink where the transferred data should be stored needs to be entered. 

For test purposes and only for public data you can use services like [Webhook](https://webhook.site/), which show all information from incoming HTTP requests.

## Consume data via Frontend using parametrization

Find and negotiate the contract offer as described above. Then Go to `Contracts` and press the button `Transfer`.

Enter a destination endpoint of your backend. In this example we will simulate the backend using a webhook endpoint.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/66c9f7e4-c4f1-4e07-8f88-16d8166f738c width=600>

Press `Show Http Datasourse Parameterization Fields`

Define the custom method (usually GET), subpath (as part of the URL between the first slash and the question mark) and query parameters. Then press `Transfer`.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/273dc6ba-f672-42e2-a66e-1a6ba37153cd width=600>

You will see the results on the webhook site. Only messages with "zustandsklasse=dicht" should be transferred.

<img src=https://github.com/Mobility-Data-Space/mobility-data-space/assets/91048868/a50bdfdb-1fb0-4e03-a087-8bcea7316637 width=600>

## Consume data via API 

First of all you need an [access token](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#access-to-api)to call your CaaS-API (for on premise connector configure your access yourself depending on authorization mechanism you are using).

Then you need to create a custom json request for the asset creation. You can use [this one](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api__request_no_params.json) as template.

Last but not least you need to send the json request to your API (in case of CaaS using the authorisation token from the auth script). You can just use [this python script](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api_request.py) as example or write your own script.
Note: use the endpoint POST `[Connector base url]/api/management/v2/transferprocesses` for the transfer process.

## Consume data via API using parametrization

Please use [this template](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/apirequest_param.json) as example. 