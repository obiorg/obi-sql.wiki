Following are some script or database on which is our database based on. 

## Countries States Cities Database:

Note:

> This database is not SQLServer language but full MYSQL so many changed need to be provide before integrated to SQL.

In order to manage country or cities, following script are recovery from : [dr5hn countries-states-cities-database](https://github.com/dr5hn/countries-states-cities-database)

It is in a separate part of the database which allow user to update it at any point when actualisation is require. 

In this group of files only “world.sql” file is required. It will create all require link. The file was add int that way by operating somes changes : 
-	Backup of database,
-	Ensure file world.sql is prepend with SQL code: 
```
USE OBI	-- which refer to database to process on 
GO
```
-	Change all error on table creation and position order
-	Prepend identity insert on  before all insert
```
SET IDENTITY_INSERT  cities ON;
SET IDENTITY_INSERT  states ON;
SET IDENTITY_INSERT  countries ON;
SET IDENTITY_INSERT  subregions ON;
SET IDENTITY_INSERT  regions ON;
GO
```
-	Pospend identity insert off  after all insert 

```
SET IDENTITY_INSERT  cities OFF;
SET IDENTITY_INSERT  states OFF;
SET IDENTITY_INSERT  countries OFF;
SET IDENTITY_INSERT  subregions OFF;
SET IDENTITY_INSERT  regions OFF;
GO
```

-	Change position of insert : region, subregions, countries, states, cities
-	Change also naming type text for special characters
-	Than you should be ready.

