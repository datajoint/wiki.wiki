The `proj` operator is used to select attributes (columns) from a relation, to rename them, or to create new calculated attributes.

## Simple projection
The simple projection selects a subset of attributes of the original relation.  However, the primary key attributes are always included. 

For example, let's say we have relation `rel` with attributes **`mouse`**, **`session`**, `session_date`, `stimulus`.