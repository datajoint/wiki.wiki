The relational data model was inspired by the concepts of *relations* in Set Theory.  Later, a formal relational data model was formulated with its terminology.  Practical programming languages, however, did not follow the relational data model closely and used another set of terms to represent related concepts.  For example, what is known as a *relation* in the formal relational model is called a *table* in SQL.  DataJoint closely adheres to the relational data model and enhances it and the formal relational terminology is appropriate.  Hence, at different points we may refer to the same things using different terms.  Sometimes we may say "a row in the table" and on other occasions "a tuple in the relation" -- both meaning the same thing. Please forgive us.  Various historical reasons have contributed to this mixture of terminologies and we will probably continue using them interchangeably. 

To help, here is a translation table:

| Database Programming | Formal Relational Model |  
|:--|:--|
| *database* | *schema* | 
| *table* | *relation*, *relvar* |
| *column* or *field* | *attribute* |
| *row* | *tuple* |

