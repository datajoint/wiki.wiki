## What's a primary key?
In relations, tuples are neither named nor numbered. Questions of the kind "What is the 10th element of this relation?" are foreign to the relational mindset. Instead, tuples are distinguished and identified by their values.  Furthermore, the entire tuple is not required.  In each relation, a subset of attributes are specifically designated to be the *primary key* -- these attributes alone are sufficient to differentiate any tuple from any other within the relation.

Each table must have exactly one [primary key](http://en.wikipedia.org/wiki/Primary_key): a subset of its attributes that uniquely identify each tuple in the table.  The database uses the primary key to prevent duplicate entries, to relate data across tables, and to accelerate data queries. The choice of the primary key will determine how you identify tuples. Therefore, make the primary key **short**, **expressive**, and **persistent**.

For example, mice in our lab are assigned unique IDs. The mouse ID number of type `smallint` can serve as the primary key for the table `Mice`.

## Datatypes in primary keys
All integer types, dates, timestamps, and short character strings make good primary key attributes. Character strings are somewhat less suitable because they can be long and because they may have invisible trailing spaces. Floating-point numbers should be avoided because rounding errors may lead to misidentification of tuples. Enums are okay as long as they do not need to be modified later when [[Foreign keys]] are already created referencing the table. Finally, DataJoint does not support blob types in primary keys.

The primary key may be composite, i.e. comprising several attributes. In DataJoint, hierarchical designs often produce tables whose primary keys comprise many attributes.

## Natural primary keys
A primary key comprising real-world attributes is a [natural primary key](http://en.wikipedia.org/wiki/Natural_key).   Natural primary keys are a good choice when such real-world attributes are already properly assigned and their permanence is ensured.  If no convenient natural key exists, an artificial attribute may be created whose purpose is to uniquely identify entities in the real world.  An institutional process must ensure the uniqueness and permanence of such an identifier. For example, the U.S. government assigns every worker an identifying attribute, the social security number, but the government must go to great lengths to ensure that this primary key is assigned exactly once by checking against other less convenient candidate keys (i.e. the combination of name, parents' names, date of birth, place of birth, etc.)  Just like the SSN, well managed primary keys tend to get institutionalized and find multiple uses.

Your lab must maintain a system for uniquely identifying important entities.  For example, experiment subjects and experiment protocols must have unique IDs.  Use these as the primary keys in the corresponding tables in your DataJoint databases.

(Editing..)
## Can I use auto-increment?

DataJoint passes auto_increment behavior to the underlying MySQL and therefore it has the same limitations:  it can only be used for tables with a single attribute in the primary key.

[4:51] 
For other tables, you can implement your own scheme, which I can describe here.

[4:55] 
In general, we consider auto_increment un-datajoint-like (if that’s a word) because it goes against the *entity integrity* principle.  Entities in the real world must already be uniquely identified by some attributes.  If they don’t already have identifying attributes, such an attribute must be invented, assigned and enforced in the real world, and used as the primary key for the corresponding table.  

Then the database can maintain entity integrity, e.g. inserting the same entity twice will result in an error.  Auto_increment breaks that contract.   However, there are exceptions when the act of performing the `insert` is the real-world entity itself.  This can be used for things like event logging, etc. (edited)

[4:58] 
If you still believe that auto_increment is the desired behavior, you can implement it for tables with compose primary keys.  For example, let’s say that you want to auto-increment `scan_idx` in a table called `Scan` whose primary key is `(animal_id, session, scan_idx)`.  Then you can do the following. (edited)

```python
nextScan = dj.U().aggr(Scan() & key, next='max(scan_idx)+1').fetch1['next']
```
