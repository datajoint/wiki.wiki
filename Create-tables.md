# Relational Data Model 
As already mentioned in [[Create a schema]], all data in DataJoint are represented in the form of tables residing in databases on the database server.  On the client side, in Python and MATLAB, each table has its own DataJoint class, which defines the table and manipulates its data.

# Notes on terminology
The relational data model was inspired by the concepts of *relations* in Set Theory.  Later, a formal relational data model was formulated with its terminology.  Practical programming languages, however, did not follow the relational data model closely and used another set of terms to represent related concepts.  For example, what is known as a *relation* in the formal relational model is called a *table* in SQL.  DataJoint closely adheres to the relational data model and enhances it and the formal relational terminology is appropriate.  Hence, at different points we may refer to the same things using different terms.  Sometimes we may say "a row in the table" and on other occasions "a tuple in the relation" -- both meaning the same thing. Please forgive us.  Various historical reasons have contributed to this mixture of terminologies and we will probably continue using them interchangeably. 

To help, here is a translation table:

| Database Programming | Formal Relational Model |  
|:--|:--|
| *database* | *schema* | 
| *table* | *relation*, *relvar* |
| *column* or *field* | *attribute* |
| *row* | *tuple* |

# Data Tiers
DataJoint categorizes each table into one of the following *tiers*:

| Tier | Description |
|:-:|:--|
|**Lookup** | General facts and settings of the data pipeline; not specific to any experiment or dataset. |
|**Manual** | Data entered manually or by third-party software. | 
|**Imported** | Data computed automatically by DataJoint classes based, in part, on external resources such as raw data storage. |
|**Computed** | data computed automatically by DataJoint classes based on data already in the database.|

Table tiers indicate to database administrators how valuable the data are. For example, manual data are most valuable. Computed data can always be deleted and recomputed.  Therefore, database administrators may opt not to back up computed data, for example, or to back up imported data less frequently than manual data.

Furthermore, the classes for *imported* and *computed* tables have additional capabilities for automated processing as described in [[Automatic computation]].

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
`dj.new` adds a little bit of convenience while some users may create the classes from scratch manually.

The important part is that the class inherits from the DataJoint class corresponding to the correct table tier: `dj.Lookup`, `dj.Manual`, `dj.Imported` or `dj.Computed`. 

The most important part of the table definition is the comment preceding the `classdef`.  DataJoint will parse this comment to define the table heading.

The class will become usable after you edit this comment as described in [[Data definition]].

## Defining a table in Python
To define a DataJoint table in Python:
1. Define a class inheriting from the appropriate DataJoint class: `dj.Lookup`, `dj.Manual`, `dj.Imported` or `dj.Computed`.
2. Decorate the class with the schema object (See [[Create a schema]])
3. Define the class property `definition` to define the table heading.

For example, the following code defines the table `Person`:
```python
import datajoint as dj
schema = dj.schema('alice_experiment', locals())

@schema 
class Person(dj.Manual):
    definition = '''
    # table definition goes here
    '''
```

The class will become usable after you edit the `definition` property as described in [[Data definition]].

## Valid class names
Note that in both MATLAB and Python, the class names must follow the CamelCase compound word notation: 
* start with a capital letter and 
* contain only alphanumerical characters (no underscores).  

Examples: 
 
### Valid class names
`TwoPhotonScan`, `Scan2P`, `Ephys`, `MembraneVoltage` 

### Invalid class names
`Two_photon_Scan` or `twoPhotonScan` `2PhotonScan`, `membranePotential`, `membrane_potential`