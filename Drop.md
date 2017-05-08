The `drop` method completely removed the table from the database, including its definition.  It also removes all dependent tables, recursively.  DataJoint will first display the tables being dropped and the number of tuples in each before prompting the user to proceed.

The `drop` method is often used during the initial design to allow altered table definitions to take effect.