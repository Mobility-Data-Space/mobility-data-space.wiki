
|Attribute| Cardinality | Type | Explanation | Example |
|-----------|---------|------|------------|--------------|
| Name |  1  |  String  | Dataset Name | Traffic situation in Hamburg|
| Version |  0..1  |  String  | Dataset Version | 1.0 |
| Asset ID |  1  |  String  | Dataset Id (in the MDS Frontend will be generated automatically) | traffic-situation-in-hamburg-1.0 |
| Descirption |  0..1  |  String with Markdown | Dataset Description | The dataset contains the traffic situation in real time on the Hamburg road network. The traffic situation is divided into 4 condition classes: **flowing traffic** (green), **heavy traffic** (orange), **slow-moving traffic** (red), **queued traffic** (dark red).|
| Keywords |  0..*  |  String []  | Keywords describing the dataset | traffic; hamburg; traffic jams |
| Language |  0..*  |  Enumeration | Language of the dataset (use "Multilingual" if more than one language is used) | German |
| Content type |  0..*  |  String | Content type of the dataset | application/json |
| Endpoint Documentation |  0..1  | URL | Documentation describing the dataset, its parameters and values | https://api.hamburg.de/datasets/v1/verkehrslage//api?f=html |
| Publisher |  0..1  | URL | Homepage of the participant who makes the dataset available within the MDS | https://mobility-dataspace.eu/ |
| Standard licence |  0..1  | URL | License under which is the dataset available | https://www.govdata.de/dl-de/by-2-0 |
| Data Category |  1  |  Enumeration | Vordefined [MDS Data Category](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Ontology#data-category) | Traffic Flow Information |
| Data Subcategory |  0..1  |  Enumeration | Vordefined [MDS Data Subcategory](https://github.com/Mobility-Data-Space/mobility-data-space/wiki/MDS-Ontology#data-subcategory) | Realtime Traffic Flow Data |