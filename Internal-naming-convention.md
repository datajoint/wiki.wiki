On the server side, DataJoint uses the following naming scheme to generate the table name corresponding to a given class:

First, the name of the class is converted from `CamelCase` to `underscore_delimited_words`.  Then the name is prefixed according to the [[Data tiers]].

Users do not need to know this convention but database administrators may set backup policies and use access based on data tiers using these patters.