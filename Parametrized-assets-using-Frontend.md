In this Best Practice Example we will retrieve traffic jam messages in json format from this [REST API endpoint](https://api.hamburg.de/datasets/v1/verkehrslage/collections/verkehrslage).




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