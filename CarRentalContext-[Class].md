This is the DbContext of the Database <br>
Set each 4 properties for 4 table <br>
OnModelCreating: contains ORM rules <br>
DbModelBuilder: contains Fluent API for Entity Framework, such as conventions, rules, mappings, exceptions.. <br>
This class is DbContext of the business side. <br>
Hold all the tables of business side <br>
Overwrite OnModelCreating and some rules <br>