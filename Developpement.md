# Here are one after the other developpement

Note devloppement start from file : 
[05_obi_0001.v1.sql](https://github.com/obiorg/obi-sql/blob/main/sql-start/05_obi_0001.v1.sql)


## Location system

The first thing was to question the need for a localization system. Indeed, every system has a system to identify where each person, company, event, etc. can take place.

The objective is not to create this type of system which even in the long term should be managed by an external API in addition to this local API.

This is why the use of the system established by [countries-states-cities-database](https://github.com/dr5hn/countries-states-cities-database) was used here. It offers the following management :
* **regions** : regions represents an area recognized in continental ways.
* **subregions** : sub-regions are areas in continents
* **countries** : the countries are located in continents and refer
* **states** : States are locations within a country
* **cities** : Cities are locations within a city
<p align="center">
<img src="https://github.com/obiorg/obi-sql/assets/19176533/fccb4a27-7c12-477a-959f-68cea5c80110" />
</p>


## Corporate group system

## User system

The user system is developed based on Auth0. This should make it possible in the future to be able to integrate user management with this functionality while currently allowing the use of a version of direct connection to the developer application in local operation.



* [User authentication module by vertabelo](https://vertabelo.com/blog/user-authentication-module/)
* [Auth0 Concept](https://auth0.com/docs/authenticate/database-connections/custom-db/overview-custom-db-connections)


obi-sql base on that produce from vertabelo the following

| Vertabelo Proposal  | obi-sql |
| ------------- | ------------- |
| ![images](https://github.com/obiorg/obi-sql/assets/19176533/8586b6f1-2b67-40c6-a9b3-b56fbd6bb251) | ![image](https://github.com/obiorg/obi-sql/assets/19176533/39cb28ae-5e28-44ef-8b8a-4fd97545b9e7) | 








