Foreign keys define relationships between different entities represented by the schema design.  

Even if you already know about foreign keys in SQL, please still read this section carefully.  DataJoint prescribes a more principled way for defining and using data dependencies than in other models and languages such as SQL.  

## Defining a foreign key
Foreign keys are defined as arrows `->` in the [[table definition]] string, pointing to another table.  Foreign keys are depicted as edges in the graph of the [[ERD]].

A foreign key may be defined from the [[primary key]] section of the definition or below the primary key divider. 

For example, the following table definition has three foreign keys, including one within the primary key.
```
# brain slice 
-> mp.Subject
slice_id        : smallint       # slice number within subject
---
-> mp.BrainRegion
-> mp.Plane
slice_date                  : date                          # date of the slicing (not patching)
thickness                   : smallint unsigned             # in microns
experimenter                : varchar(20)                   # person who performed this experiment (or most of it)
```

