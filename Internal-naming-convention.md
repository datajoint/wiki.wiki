On the server side, DataJoint uses the following naming scheme to generate the table name corresponding to a given class:

First, the name of the class is converted from `CamelCase` to `underscore_delimited_words`.  Then the name is prefixed according to the [[Data tiers]].

For example:

The table for the class `StructuralScan` subclassing `dj.Manual` will be named `structural_scan`. 

The table for the class `SpatialFilter` subclassing `dj.Lookup` will be named `#spatial_filter`.

[[Part tables]] are treated differently.  They are prefixed by the name of their master table, separated by two underscores.

For example:

The table for the class `Channel(dj.Part)` with the master `Ephys(dj.Imported)` will be named `__ephys__channel`.

DataJoint users do not need to know these conventions. However, database administrators may set backup policies and use access based on data tiers using these patters.