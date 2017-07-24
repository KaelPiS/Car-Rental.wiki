This class is an abstract class <br>
It takes 2 arguments: a class which inherits from IIdentifiableEntity and a DbContext <br>
It contains basics methods for working on an entity <br>
The reason for having 2 DataRepositoryBase classes( one on Core.Common and one on CarRental.Data.Data Repositories) is for avoiding retyping the same DataContext(in this case is CarRentalContext) <br>