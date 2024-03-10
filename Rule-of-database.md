As per all development, database must respect English coding and or declaration in naming, field, descriptions, or comment.

# Reference SQL Script or database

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





# SQL comment


When create SQL instruction comment is mandatory where efficiency is required and stop as where information for dummies is require.

It important to use following structure for each prepend table to create: 
```
-------------------------------------------------------------------------------
--
-- CREACTION DE LA TABLE TABLENAME
--
-- Description : 
-- 
--
-- Exemple(s) :
--
-------------------------------------------------------------------------------
```






# Minimal table content


All create tables must define following structure and attribute: 
-	id : 
an auto incrementation field to let all row unique in a way. It is no mandatory this one should be primary key but recommended to put it in unique index. 
Example: 

CREATE UNIQUE INDEX ui_entities_id ON entities (id ASC);

-	deleted : 
a boolean value which indicate if current row is not available for normal use and should no longer be suggest in normal request. 
All standard request value from databases should include filter where deleted value is false. (WHERE deleted = false)

-	created :
a timestamp value which contains date of creation of the specified row. It is auto generated on create. 

-	changed : 
a timestamp value which contains date of last creation or change of the specified row. It is auto generated on create and on changed. 

The following list **defined exception** in system tables: 
-	gender
-	

Note: as the created and changed attributes are auto full filled a trigger should always be defined on changed. Example:
```
GO
CREATE TRIGGER tgr_entities_changed ON entities
	AFTER UPDATE AS UPDATE entities
	SET changed = GETDATE()
	WHERE id IN (SELECT DISTINCT id FROM Inserted)
GO
```







# Standard types Fields and size


* _**VARCHAR (45):**_
Should be use when for a code or shorter name.

* _**VARCHAR (255):**_
Should be use for designation, small comment, or description,

* _**VARCHAR (512)**_
Should be use for path – directory, files, …

* _**VARCHAR (1024)**_
Should be use for small picatures, …







# Naming convention



### Table:


Fields or Attributes: 
All attributes need to be defined in lower case as per first word.
When an attribute require combine text none of the character “-“ or “_” should be used but only Upper case : 
	GOOD 	:  cEntreprise, 
	BAD	: c_Entreprise or c_entreprise, 


### Trigger: 
When create a trigger this one should be defined with prefix “tgr_” following by table name “tableName_” finishing by field attribute name “attributeName”. 
Example:
-	table “entities” contain a trigger on “changed” value while update
tgr_entities_changed







