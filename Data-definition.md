As described in [[Create tables]], both MATLAB and Python use the same data definition language to define the table heading.  In Python, the table definition is contained in the `definition` property of the class.  In MATLAB, the table definition is contained in the first block comment in the class definition file.

Tables have rows and columns.  Each column has a name and a datatype.  Rows don't have names or numbers and can only be identified by their contents.

## Table definition format
The table definition consist of lines.  Each line can be one of the following:
* The optional first line starting with a `#` provides a description of the table's purpose. It may also be thought of as the table's long title.
* A new attribute definition in the format `name = default : datatype  # comment`, where the default and the comment are optional. (See [[Data types]].)
* The divider `---` (at least three dashes) separating primary key attributes above from non-primary attributes below.
* A foreign key in the format `-> ReferencedTable`. (See [[Foreign keys]].)

For example, the table for Persons may have the following definition:
```
# Persons in the lab
username :  varchar(16)   #  username in the database
---
full_name : varchar(255)   
start_date :  date   # date when joined the lab
```

This will define the table with columns `username`, `full_name`, and `start_date`, in which `username` is the *primary key*.

## Primary key
### What's a primary key?
In relations, tuples are not named or numbered.  Instead, they are distinguished and identified by the values of their attributes.  

Each table must have exactly one [primary key](http://en.wikipedia.org/wiki/Primary_key): a subset of its attributes that uniquely identify each tuple in the table.  The database uses the primary key to prevent duplicate entries, to relate data across tables, and to accelerate data queries. The choice of the primary key will determine how you identify tuples. Therefore, make the primary key **short**, **expressive**, and **persistent**.
For example, mice in our lab are assigned unique IDs. The mouse ID number of type `smallint` can serve as the primary key for the table `Mice`.

### Datatypes in primary keys
All integer types, dates, timestamps, and short character strings make good primary key attributes. Character strings are somewhat less suitable because they can be long and because they may have invisible trailing spaces. Floating-point numbers should be avoided because rounding errors may lead to misidentification of tuples. Enums are okay as long as they do not need to be modified later when [[Foreign keys]] are already created referencing the table. Finally, DataJoint does not support blob types in primary keys.

The primary key may be composite, i.e. comprising several attributes. In DataJoint, hierarchical designs often produce tables whose primary keys comprise many attributes.

### Natural primary key
A primary key comprising real-world attributes is a [natural primary key](http://en.wikipedia.org/wiki/Natural_key).   Natural primary keys are a good choice when such real-world attributes are already properly assigned and their permanence is ensured.  If no convenient natural key exists, an artificial attribute may be created whose purpose is to uniquely identify entities in the real world.  An institutional process must ensure the uniqueness and permanence of such an identifier. For example, the U.S. government assigns every worker an identifying attribute, the social security number, but the government must go to great lengths to ensure that this primary key is assigned exactly once by checking against other less convenient candidate keys (i.e. the combination of name, parents' names, date of birth, place of birth, etc.)  Just like the SSN, well managed primary keys tend to get institutionalized and find multiple uses.

Your lab must maintain a system for uniquely identifying important entities.  For example, experiment subjects and experiment protocols must have unique IDs.  Use these as the primary keys in the corresponding tables in your DataJoint databases.

# Examples
TODO: