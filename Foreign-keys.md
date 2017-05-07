Foreign keys define relationships between different entities represented by the schema design.  

Even if you already know about foreign keys in SQL, please still read this section carefully.  DataJoint prescribes a more principled way for defining and using data dependencies than in other models and languages such as SQL.  

## Defining a foreign key
Foreign keys are defined as arrows `->` in the [[table definition]] string, pointing to another table.  Foreign keys are depicted as edges in the graph of the [[ERD]].

A foreign key may be defined from the [[primary key]] section of the definition or below the primary key divider. 

