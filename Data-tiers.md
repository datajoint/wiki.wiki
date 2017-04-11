DataJoint assigns all tables to one of the following data tiers that differentiate how the data originate.

| Tier | Superclass | Description |
|:-:|:--|
|**Lookup** | `dj.Looup` | General facts and settings of the data pipeline; not specific to any experiment or dataset. |
|**Manual** | `dj.Manual` | Data entered manually or by third-party software. | 
|**Imported** | `dj.Imported` | Data computed automatically by DataJoint classes based, in part, on external resources such as raw data storage. |
|**Computed** | `dj.Computed` | Data computed automatically by DataJoint classes based on data already in the database.|

Table tiers indicate to database administrators how valuable the data are. For example, manual data are most valuable. Computed data can always be deleted and recomputed.  Therefore, database administrators may opt not to back up computed data, for example, or to back up imported data less frequently than manual data.

Furthermore, the classes for *imported* and *computed* tables have additional capabilities for automated processing as described in [[Automatic computation]].

# How to specify a table's tier

The tier of a table is specified by the superclass of its class.   

# Part tables
[[Part tables]] do not have their tier.  Instead, they share the same tier as their master table. 

# Internal naming convention
