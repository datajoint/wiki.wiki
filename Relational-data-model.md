The relational data model relies on a few basic concepts.  These concepts may be rather abstract so you might like to come back to review these after trying some examples.

1. All data are represented as collections of simple tables (also called *relations*).
1. Relations have named columns (also called *attributes*) with a fixed data type.
1. Relations have unique rows (also called *tuples*).
1. Tuples in a given relation are independent of each other and represent a real-world *entities* or a *relationships* between entities.  This distinctions is subtle because some relationships may be thought of as entities.  Thus each relation may thought to represent a 
1. Attributes values in each tuple are *atomic*, i.e. the database does not break them up into further parts.
1. Some relations are *base relations*, i.e. they represent stored data and have names.
1. Related base relations are organized into named groups called *schemas*.
1. Other relations are *derived relations*: they are formed by applying *relational operators* to other relations.
1. Each relation (whether base or derived) has a primary key: a subset of its attributes that uniquely distinguish tuples in the relation. 

## Terminology