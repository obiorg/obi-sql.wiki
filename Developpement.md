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
<img src="https://github.com/obiorg/obi-sql/assets/19176533/5c8c7296-8c03-4fb8-bbfc-1576c421df80" />
</p>

## Corporate group system

## User system