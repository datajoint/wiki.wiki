# Relational Data Model 
As already mentioned in [[Create a schema]], all data in DataJoint are represented in the form of tables residing in databases on the database server.  On the client side, in Python and MATLAB, each table has its own DataJoint class, which defines the table and manipulates its data.

# Notes on terminology
The relational data model was inspired by the concepts of *relations* in Set Theory.  Later, a formal relational data model was formulated with its terminology.  Practical programming languages, however, did not follow the relational data model closely and used another set of terms to represent related concepts.  For example, what is known as a *relation* in the formal relational model is called a *table* in SQL.  DataJoint closely adheres to the relational data model and enhances it and the formal relational terminology is appropriate.  Hence, at different points we may refer to the same things using different terms.  Sometimes we may say "a row in the table" and on other occasions "a tuple in the relation" -- both meaning the same thing. Please forgive us.  Various historical reasons have contributed to this mixture of terminologies and we will probably continue to use these terms interchangeably. To help, here is a translation table.

| Database Programming | Formal Relational Model |  
|:--|:--|
| *database* | *schema* | 
| *row* | *tuple* |
| *column* or *field* | *attribute* |
| *table* | *relation*, *relvar* |

# Data Tiers
All tables in DataJoint fall into one of four categories or tiers

| Tier | Description |
|:-:|:--|
|**Lookup** | General facts and settings of the data pipeline; not specific to any experiment or dataset. |
|**Manual** | Data entered manually or by third-party software. | 
|**Imported** | Data computed automatically by DataJoint classes based, in part, on external resources such as raw data storage. |
|**Computed** | data computed automatically by DataJoint classes based on data already in the database.|

Table tiers indicate to database administrators how valuable the data are. For example, manual data are most valuable. Computed data can always be deleted and recomputed.  Therefore, database administrators may opt not to back up computed data, for example, or to back up imported data less frequently than manual data.

# Defining a table 

## Defining a table in MATLAB
DataJoint for MATLAB provides the interactive script `dj.new` for creating a new table.  It will prompt to enter the new table's class name in the form `package.ClassName`.  This will create the file `+package/ClassName.m`.

For example, define the table `experiment.Person`
```
>> dj.new
Enter <package>.<ClassName>: experiment.Person

Choose table tier:
  L=lookup
  M=manual
  I=imported
  C=computed
  P=part
 (L/M/I/C/P) > M
```
This will create the file `+experiment/Person.m` with the following contents:
```matlab
%{
# my newest table
# add primary key here
-----
# add additional attributes
%}

classdef Person < dj.Manual
end
```

## Creating a table in Python

## Table definition