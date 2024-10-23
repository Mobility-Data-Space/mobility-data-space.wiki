## Data transfer

First of all you need an [access token](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Offer-data#access-to-api) to call your CaaS-API (for on premise connector configure your access yourself depending on authorization mechanism you are using).

Then you need to create a custom json request. You can use [this one](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api__request_no_params.json) as template.

Last but not least you need to send the json request to your API (in case of CaaS using the authorisation token from the auth script). You can just use [this python script](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/api_request.py) as example or write your own script.
Note: use the endpoint POST `[Connector base url]/api/management/v2/transferprocesses` for the transfer process.

If you want to make a continuous or repetitive data requests, write a script that executes the above request in a predefined cycle.  
 
If you want to make several different data requests at the same time, use several scripts in parallel.

## Consume data via API using parametrization

Please use [this template](https://github.com/Mobility-Data-Space/mobility-data-space/blob/main/templates/apirequest_param.json) as example. 
<br/>

## Postman collection

Use [Postman](https://www.postman.com/) and import the [collection](https://github.com/sovity/edc-extensions/blob/main/docs/api/postman_collection.json). 

Depending on your configuration changes, you need to adjust variables on collection `MDV > Variables > Current Value`. Please note, that `api_key` needs to be aligned with `EDC_API_AUTH_KEY` in the docker-compose.yaml
