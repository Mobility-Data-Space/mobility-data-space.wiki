The Mobility Data Space is using the MDS Ontology based on [MobilityDcat AP controlled vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/drafts/latest/index.html#controlled-vocabularies-to-be-used) for the description of additional mobility related metadata attributes.

## Data category
Data Category is mandatory and represented as enumeration.
 ```
    Air and Space Travel
    Cycle Network Data
    Dynamic Traffic Signs and Regulations
    Filling and Charging Stations
    Freight and Logistics
    General Information for Trip-Planning
    Parking, Service and Rest Area Information
    Pedestrian Network Data
    Public Transport Non-Scheduled Transport
    Public Transport Scheduled Transport
    Real-Time Traffic Data
    Road Events and Conditions
    Road Work Information
    Sharing and Hiring Services
    Static Road Network Data
    Static Traffic Signs and Regulations
    Toll Information
    Waterways and Water Bodies
    Other
```
## Data Subcategory
Data Subcategory is optional and represented as enumeration.

```
    Air and Space Travel
    Cycle Network Data
        Network Closures/Diversions
        Network Detailed Attributes
        Network Geometry and Lane Character
    Dynamic Traffic Signs and Regulations
        Bridge Closures and Access Conditions
        Direction of Travel on Reversible Lanes
        Dynamic Overtaking Bans on Heavy Goods Vehicles
        Dynamic Speed Limits
        Lane Closures and Access Conditions
        Other Access Restrictions and Traffic Regulations
        Other Temporary Traffic Management Measures or Plans
        Road Closures and Access Conditions
        Tunnel Closures and Access Conditions
    Filling and Charging Stations
        Availability of Charging Points for Electric Vehicles
        Availability of Filling Stations
        Location and Conditions of Charging Points
        Location and Conditions of Filling Stations
    Freight and Logistics
        Availability of Delivery Areas
        Freight Delivery Regulations
        Location of Delivery Areas
    General Information for Trip-Planning
        Address Identifiers
        Parameters Needed to Calculate Costs
        Parameters Needed to Calculate Environmental Factors
        Points of Interest
        Topographic Places
    Parking, Service and Rest Area Information
        Bike-Parking Locations
        Car Parking Availability
        Car Parking Locations and Conditions
        Park and Ride Stops
        Service and Rest Area Availability
        Service and Rest Area Locations and Conditions
        Truck Parking Availability
        Truck Parking Locations and Conditions
    Pedestrian Network Data
        Pedestrian Accessibility Facilities
        Pedestrian Network Geometry
    Public Transport Non-Scheduled Transport
        Accesibility Information for Vehicles
        Environmental Standards for Vehicles
        Fares
        Locations and Stations
        Provider Data
        Reservation and Purchase Options
        Service Areas and Service Times
    Public Transport Scheduled Transport
        Basic Commercial Conditions
        Basic Common Standard Fares
        Common Fare Products
        Connection Links
        Disruptions, Delays, Cancellations
        Environmental Standards for Vehicles
        Hours of Operation
        Network Topology and Routes/Lines
        Operational Calendar
        Passenger Classes
        Planned Interchanges between Scheduled Services
        Purchase Information
        Real-Time Estimated Departure and Arrival Times
        Special Fare Products
        Stop Facilities Accessibility and Paths within Facility
        Stop Facilities Geometry and Map Layout
        Stop Facilities Location and Features
        Stop Facilities Status of Features
        Timetables Static
        Transport Operators
        Vehicle Details
    Real-Time Traffic Data
        Current Travel Times
        Expected Delays
        Location and Length of Queues
        Predicted Travel Times
        Speed
        Traffic Data at Border Crossings to Third Countries
        Traffic Volume
        Waiting Time at Border Crossings to Non-EU Member States
    Road Events and Conditions
        Accidents and Incidents
        Hazard Warnings
        Poor Road Conditions
        Road Weather Conditions
    Road Work Information
        Long-Term Road Works
        Short-Term Road Works
    Sharing and Hiring Services
        Bike-Hiring Availability
        Bike-Hiring Stations
        Bike-Sharing Availability
        Bike-Sharing Locations and Stations
        Car-Hiring Stations
        Car-Hiring Availability
        Car-Sharing Availability
        Car-Sharing Locations and Stations
        Environmental Standards for Vehicles
        E-Scooter-Sharing Availability
        E-Scooter-Sharing Locations and Stations
        Payment Methods
    Static Road Network Data
        Geometry
        Gradients
        Junctions
        Number of Lanes
        Road Classification
        Road Width
    Static Traffic Signs and Regulations
        Bridge Access Conditions
        Other Static Traffic Signs
        Other Traffic Regulations
        Permanent Access Restrictions
        Speed Limits
        Traffic Circulation Plans
        Tunnel Access Conditions
    Toll Information
        Applicable Road User Charges and Payment Methods
        Identification of Tolled Roads
        Location of Tolling Stations
        Payment Methods for Tolls
    Waterways and Water Bodies
    Other
```

## Transport Mode
Transport Mode is optional and represented as enumeration.

```
    Air 
    Bicycle 
    Bike Hire 
    Bike Sharing 
    Bus 
    Car 
    Car Hire 
    Car Pooling 
    Car Sharing 
    E-Scooter 
    Long-Distance Coach 
    Long-Distance Rail 
    Maritime 
    Metro, Subway Train 
    Motorcycle
    Pedestrian
    Regional and Local Rail
    Ride Pooling
    Shuttle Bus
    Shuttle Ferry
    Taxi
    Tram, Light Rail
    Truck
    Other 
```

## Data Model
Data Model is optional and represented as free string (e.g. DATEX II).

## Georeference Method
Georeference Method is optional and represented as free string (e.g. Open-LR).