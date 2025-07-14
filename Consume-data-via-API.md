## Data transfer

First of all you need a valid contract, which you can [negotiate via Frontend](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Consume-data-via-Frontend#contract-negotiation).

As next step you need an [access token](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#access-to-api) to call your CaaS-API (for on premise connector configure your access yourself depending on authorization mechanism you are using).

Then you need to create a custom json request. You can use [this one](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api__request_no_params.json) as template.

Last but not least you need to send the json request to your API (using the authorisation token). 
Note: use the endpoint POST `[Connector base url]/api/management/v2/transferprocesses` for the transfer process.

If you want to make a continuous or repetitive data requests, write a script that executes the above request in a predefined cycle. You can use [this script](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/mangement_api_request.py) as starting point.
 
If you want to make several different data requests at the same time, use several scripts in parallel.

### Postman collection

Use the same [Postman collection](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data-via-API#postman-collection) as for data offering.

## Consume data via API using parametrization

TBD

