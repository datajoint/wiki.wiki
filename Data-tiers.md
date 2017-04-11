DataJoint assigns all tables to one of the following data tiers that differentiate how the data originate.

| Tier | Description |
|:-:|:--|
|**Lookup** | General facts and settings of the data pipeline; not specific to any experiment or dataset. |
|**Manual** | Data entered manually or by third-party software. | 
|**Imported** | Data computed automatically by DataJoint classes based, in part, on external resources such as raw data storage. |
|**Computed** | data computed automatically by DataJoint classes based on data already in the database.|

Table tiers indicate to database administrators how valuable the data are. For example, manual data are most valuable. Computed data can always be deleted and recomputed.  Therefore, database administrators may opt not to back up computed data, for example, or to back up imported data less frequently than manual data.

Furthermore, the classes for *imported* and *computed* tables have additional capabilities for automated processing as described in [[Automatic computation]].

