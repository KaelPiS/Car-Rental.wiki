# IEntensibleDataObject <br>
This interface makes entities become version tolerant. Meaning that if they received data they can not accommodate, they would accept that data silently and store it in ExtensionData. This will prevent the entities from cracking the contract. <br>

# IIdentifiableEntity <br>
This interface let the data access layer know which property in the entities is ID. Basicly it is primary key in DB Entity Framework.<br>

# IAccountOwnedEntity <br>
This interface return the user account ID. <br>
This interface for security purposes
