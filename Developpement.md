# Here are one after the other developpement

Note devloppement start from file : 
[05_obi_0001.v1.sql](https://github.com/obiorg/obi-sql/blob/main/sql-start/05_obi_0001.v1.sql)
> Information of locations will be fill by [20_obi_fill_0001.sql](https://github.com/obiorg/obi-sql/blob/main/sql-start/20_obi_fill_0001.sql)
> System information of database need to be done by with [20_obi_fill_0002.sql]()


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
<img src="https://github.com/obiorg/obi-sql/assets/19176533/4976a61b-dee1-4a0c-9549-22f044c11839" />
</p>






## Corporate group system

The business organization system is based on a 3-level system. These levels are broken down as follows.
* The entities:
Entities refer to a group or investors which are involved in one or more markets. Ex: Castel Group.

An entity is characterized by a designation and location information. It can have a proprietary logo and be considered main (main). A year of creation can be entered.

* The bussinesses:

A bussiness refers to an organization generally based on identical main financial management and in the same environment (country).

A bussiness is characterized by a code, a designation and above all refers to an entity (group or investor). Location information, logo, main information, year of construction and its state (active/inactive) can be specified.

A bussiness allows the grouping of value-added operations that depend on or are made up of companies.

* Companies :

A company refers to an operational organization, the product of the activity generating it. It contains the activities and the stakeholders acting on it.

A company is characterized by a code, a designation and above all its association with a business. The company may be recognized as main in the business. Information on the year of construction, logo, activation or location can be associated.

<p align="center">
<img src="https://github.com/obiorg/obi-sql/assets/19176533/3ce147fc-5709-471c-b7d2-d267fe34720a" />
</p>








## User system

The user system is developed based on Auth0. This should make it possible in the future to be able to integrate user management with this functionality while currently allowing the use of a version of direct connection to the developer application in local operation.



* [User authentication module by vertabelo](https://vertabelo.com/blog/user-authentication-module/)
* [Auth0 Concept](https://auth0.com/docs/authenticate/database-connections/custom-db/overview-custom-db-connections)


obi-sql base on that produce from vertabelo the following

<p align="center">
<table>
<tr><th>Vertabelo Proposal</th><th>obi-sql</th></tr>

<tr><td><img src="https://github.com/obiorg/obi-sql/assets/19176533/8586b6f1-2b67-40c6-a9b3-b56fbd6bb251" /></td>
<td><img src="https://github.com/obiorg/obi-sql/assets/19176533/7c363640-7b30-4c7a-84c6-69ad03cf250c" /></td></tr>
</table>
</p>








## Driver & Machines

We introduce here context of machinery. Machinery is unitary or a consortium of machines associated with one or more controllers called CPUs.

> NB: The term machinery is selected to avoid possible confusion with equipment. Ex: a CO2 production station is made up of a set of equipment but this equipment is not subject to a controller. Very often a single controller makes it possible to control all of those (of this machinery).

To identify these controllers, it is necessary to define a machine which consists of access information to it: the entry door and the method.

As predefined, the machines will need Ethernet connection information (an IP address), connection to the controller (rack, slot, address, node, etc.) depending on the technology.

To access low-level controllers, this requires validation of a communication medium (communication method). We will describe this by a **driver**.
A **driver** will make it possible to describe the means used to reach and communicate with a machine

As the drivers are proprietary, they are _not affiliated with the organization_ and will not carry this information.
Unlike the driver, the _machines are specific to a company_ and will therefore be attached to it.


<p align="center">
<img src="https://github.com/obiorg/obi-sql/assets/19176533/56ba038c-b8ca-4ffd-b32e-bdc0aca91377" />
</p>









## Tags system


<p align="center">
<img src="https://github.com/obiorg/obi-sql/assets/19176533/b444e7ee-b24e-4c33-9a6f-b07be106643f" />
<br />

![image](https://github.com/obiorg/obi-sql/assets/19176533/675948be-f064-49ab-b528-06315a4fa73a)

</p>











## Basic Persistence


<p align="center">
<img src="https://github.com/obiorg/obi-sql/assets/19176533/56ba038c-b8ca-4ffd-b32e-bdc0aca91377" />
</p>








