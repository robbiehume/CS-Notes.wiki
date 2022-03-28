#### Complex Queries
* Start with the data model: 
		Which tables store which data and the nature of relations b/w these tables
* First step is to determine which tables will be used, determined by:
		All tables containing data needed to display the result
		If any of these tables are not directly related, also include all tables between them and figure out how to join them correctly
* Start with smaller/simpler queries and put them together, checking the results along the way

#### [Approach to Complex SQL Queries](https://www.youtube.com/watch?v=Vy8NRI24aXg)
* 0.1. look at the question, what will I need?
    * What tables?
    * GROUP BY?
    * Subquery?
    * Outer joins?
    * Big expressions?
* 0.2. get some working code
* Get the joins right 
    * Add one join at a time and test/verify along the way
* Write any expressions, and verify them
    * For verification, do them in a select clause even if you may use it elsewhere
* Write any where clause expressions, and verify them
* Arrange the columns and rows to visualize how the grouping will take place
* Add the grouping, visually verify
* Add the having clause
* Add the order by
* Tidy up the code
