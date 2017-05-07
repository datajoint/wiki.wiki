As described in [[Create tables]], both MATLAB and Python use the same data definition language to define the table heading.  In Python, the table definition is contained in the `definition` property of the class.  In MATLAB, the table definition is contained in the first block comment in the class definition file.  Note that although it looks like a mere comment, the table definition in MATLAB is parsed by DataJoint.  This solution thought to be convenient since MATLAB does not provide convenient syntax for multiline strings. 

Tables have rows and columns.  Each column has a name and a datatype.  Rows don't have names or numbers and can only be identified by their contents.

For example, the following code in MATLAB and Python defines the same table, `User` that contains users of the database:

MATLAB:
```matlab
%{
# database users
username : varchar(20)   # unique user name
---
first_name : varchar(30)  
last_name  : varchar(30) 
role : enum('admin', 'contributor', 'viewer')
%}
classdef User < dj.Manual
end
```

Python:
```python
@schema
class User(dj.Manual):
    definition = """
    # database users
    username : varchar(20)   # unique user name
    ---
    first_name : varchar(30)  
    last_name  : varchar(30) 
    role : enum('admin', 'contributor', 'viewer')
    """
```

Both define the class `User` that creates the table in the database and provides all its data manipulation functionality. 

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

This will define the table with columns `username`, `full_name`, and `start_date`, in which `username` is the [[Primary key]].

## When are tables 