Let us consume the same data offer as described [hier](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/Parametrized-assets-via-UI:-offering-und-consumption).

Pre-condition: the data offer exists and was successfully negotiated.

First of all you need an access token to call your CaaS-API. Please contact your CaaS-Provider to get your client id, client secret and access token url of your CaaS. Then you can run the following script.
<pre>
curl \
-d 'grant_type=client_credentials' \
-d 'client_id=[Please set your client id]' \
-d 'client_secret=[Please set your client secret]' \
'[Please set the access token url]'
</pre>

Then you need a custom json request for transfer process initiating. Please use the following one as template. 
<pre>
{
   "type":"PARAMS_ONLY",
   "params":{
      "contractAgreementId":"[Please set your contract agreement id which can be found under 'Contracts']",
      "dataSinkProperties":{
         "type":"HttpData",
         "baseUrl":"[Please set your data sink address, e.g. webhook]",
         "method":"POST"
      },
      "properties":{
         "method":"GET",
         "pathSegments":"Please set your custom path e.g. /datasets/v1/verkehrslage/collections/verkehrslage/items",
         "queryParams":"Please set parameters you needed e.g. f=json&zustandsklasse=dicht",
      }
   }
}
</pre>