Foreign keys define relationships between different entities represented by the schema design.  

Even if you already know about foreign keys in SQL, please still read this section carefully.  DataJoint prescribes a more principled way for defining and using data dependencies than in other models and languages such as SQL.  

## Defining a foreign key
Foreign keys are defined as arrows `->` in the [[table definition]] string, pointing to another table.  Foreign keys are depicted as edges in the graph of the [[ERD]].

A foreign key may be defined as part of the [[primary key]] or not. 

For example, the following definition for the table `mp.Slice` has three foreign keys, including one within the primary key.
```
# brain slice 
-> mp.Subject
slice_id        : smallint       # slice number within subject
---
-> mp.BrainRegion
-> mp.Plane
slice_date        : date                 # date of the slicing (not patching)
thickness         : smallint unsigned    # slice thickness in microns
experimenter      : varchar(20)          # person who performed this experiment 
```
You can examine the resulting table heading in MATLAB as 
```matlab
show(mp.BrainSlice)
```
or in Python as 
```python
mp.BrainSlice().heading
```
For `mp.Slice` it may look something like 
```
subject_id      : char(8)        # experiment subject id
slice_id        : smallint       # slice number within subject
---
brain_region        : varchar(12)        # abbreviated name for brain region
plane               : varchar(12)        # plane of section
slice_date          : date               # date of the slicing (not patching)
thickness           : smallint unsigned  # slice thickness in microns
experimenter        : varchar(20)        # person who performed this experiment 
```
This heading reflect the actual columns in the table.  The foreign keys have been replaced by the primary key attributes of the referenced tables, including their data type and comment.

## The effect of foreign keys
The foreign key `-> A` in the definition of table `B` has several effects:
1. The primary key attributes of `A` are made part of `B`'s definition.
2. A foreign key constraint is created in `B` with reference to `A`.
3. If one does not already exist, an index is created to speed up searches in `B` for matches to `A`.  (The reverse search is already fast because it uses the primary key of `A`.)


## Referential integrity

## Join compatibility 

## Renamed foreign keys

## Foreign key options