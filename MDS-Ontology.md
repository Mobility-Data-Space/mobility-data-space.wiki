The Mobility Data Space uses the MDS Ontology for description of additional mobility related metadata attributes.

# Additional Metadata Attributes
## Data category
Data Category is mandatory and represented as enumeration.
* Traffic Information
* Roadworks and Road Conditions
* Traffic Flow Information
* Parking Information
* Fuel Price and Electromobility
* Traffic Signs and Speed Information
* Weather Information
* Public Transport Information
* Shared and On-Demand Mobility
* Infrastructure and Logistics
* Various

## Data Subcategory
Data Subcategory is optional and represented as enumeration. Please find parent category in parentheses:
* Roadworks (Roadworks and Road Conditions)
* Road Conditions (Roadworks and Road Conditions)  


* Realtime Traffic Flow Data (Traffic Flow Information)  


* Fuel Price (Fuel Price and Electromobility)
* Electromobility (Fuel Price and Electromobility)  


* Dynamic Speed Information (Traffic Signs and Speed Information)
* Dynamic Traffic Signs (Traffic Signs and Speed Information)
* Static Traffic Signs (Traffic Signs and Speed Information)  


* Timetables (Public Transport Information)
* Fare (Public Transport Information)
* Location Information (Public Transport Information)  


* General Information About Planning Of Routes (Infrastructure and Logistics)
* Pedestrian Networks (Infrastructure and Logistics)
* Cycling Networks (Infrastructure and Logistics)
* Road Network (Infrastructure and Logistics)
* Water Routes (Infrastructure and Logistics)  


* Cargo & Logistics (Various)
* Toll Information (Various)

## Transport Mode
Transport Mode is optional and represented as enumeration.
* Road
* Rail
* Water
* Air

## Data Model
Data Model is optional and represented as free string (e.g. DATEX II).

## Georeference Method
Georeference Method is optional and represented as free string (e.g. Open-LR).

# Need for adjustments
If you need additional attributes or expansion of the existing enumerations to better describe your data offering, please send your feedback to us or sign up to participate in technical working groups. The intent of the MDS is to further develop the data space in collaboration with participants.