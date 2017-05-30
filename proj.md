The `proj` operator is used to select attributes (columns) from a relation, to rename them, or to create new calculated attributes.

## Simple projection
The simple projection selects a subset of attributes of the original relation.  However, the primary key attributes are always included. 

For example, let relation `rel` have attributes **`mouse`**, **`session`**, `session_date`, `stimulus`, and `behavior`.  The primary key attributes are in bold.  

Then `rel.proj()` will have attributes **`mouse`** and **`session`**.

`rel.proj('mouse')` will have attributes **`mouse`** and **`session`**.

`rel.proj('behavior', 'stimulus')` will have attributes **`mouse`**, **`session`**, `behavior`, and `stimulus`.

## Renaming
In addition to selecting attributes, `proj` can rename them.  Any attribute can be renamed, including primary key attributes. 

In Python, this is done using keyword arguments:  `rel.proj(new_attr='old_attr')`

In MATLAB, renaming is done using a string: `rel('old_attr->new_attr')`.

For example, let relation `rel` have attributes **`mouse`**, **`session`**, `session_date`, `stimulus`, and `behavior`.  The primary key attributes are in bold.  

Then `rel.proj(animal='mouse', 'stimulus')`  (Python) and `rel.proj('mouse->animal', 'stimulus')` (MATLAB) will have attributes **`animal`**, **`session`**, and `stimulus`.

## Computing


