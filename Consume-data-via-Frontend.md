## Contract negotiation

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

## Data transfer

To transfer the data to your desired data sink go to the `Contracts` page. On this page, all your contract agreements are displayed, consuming as well as providing contract agreements. You can quickly distinguish consuming and providing contracts with the arrow left to the Contract Agreement (Up = providing, Down = Consuming). You can inspect details on the contract agreements by clicking on a single contract agreement.

When clicking on a contract agreement a pop-up window will show up and display details on the contract agreement.

![transfer](https://github.com/user-attachments/assets/1c0b9814-8848-4b1e-946a-1e1e12b4534f)

By  pressing the Transfer button, the following pop-up window then appears.

![transfer2](https://github.com/user-attachments/assets/ab2318f4-0f2d-43be-85eb-b106f0eb0632)

To transfer data to a REST API endpoint, you need to select the HTTP-method and provide the URL of your the data-sink.

If your data-sink is protected by, for example, required headers or authentification, these can also be added in here.

For test purposes and only for public data you can use services like [Webhook](https://webhook.site/), which show all information from incoming HTTP requests.
### Push

In a **Push** transfer, the provider sends the data directly to the consumer’s endpoint.  
To initiate a Push transfer, fill in the following fields:

- **Type**  
  The transfer type (e.g., REST-API Endpoint).

- **Data address PULL**  
  Leave this unchecked for Push transfers.

- **Method**  
  The HTTP method used to send the data (e.g., `POST`).

- **Base URL \***  
  The consumer’s endpoint that will receive the pushed data.  
  This field is mandatory.

- **Path**  
  Optional URL path appended to the Base URL.

You can also add **Query Params**, **Authentication**, or **Additional Headers** if required by the consumer endpoint.
<img width="751" height="783" alt="Bildschirmfoto 2025-12-01 um 11 37 12" src="https://github.com/user-attachments/assets/73781674-6e7c-4724-912e-142ac93d012a" />

### Pull

In a **Pull** transfer, the consumer retrieves the data from the provider.  
To enable Pull, select the transfer type and activate the checkbox:

- **Data address PULL**  
  Check this box to switch the transfer mode to Pull.

When Pull is enabled, the consumer will call the provider’s endpoint to fetch the data.  
No additional fields are shown in the UI for Pull transfers.

Pull is typically used when the consumer initiates the data request and the provider exposes an endpoint where the data can be retrieved.

<img width="751" height="783" alt="Bildschirmfoto 2025-12-01 um 11 43 39" src="https://github.com/user-attachments/assets/07aaad79-4387-4efc-b751-412e85e93fa2" />

### Transfer history

The Transfer History page provides a list of all incoming and outgoing data transfers that were started with this Connector.

![transfer3](https://github.com/user-attachments/assets/7e706bff-10e8-42d4-bc98-94ca7ad8fc8a)

You can for example identify the date, the involved asset, the state, the counterpart MDS Connector ID, the involved connectors or look up further details with a click on `Show details`.
