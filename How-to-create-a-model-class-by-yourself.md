# Creating a model-class
## Parent-Class "Model"
The parent-class of all models is the class "Model". This class is responsible for the database and the queryParams. 
### database
An instance of the class "Database" that is used to connect to the database. (protected static)
### queryParams
The queryParams (query parameter) are parameters (associative array) for sql commands. They get used when you query the database and you give your prepared statement with them (example below:"General model-build"). 
## General model-build
All models should extend the parent model-class named "Model" (Model.php).
First there should be declared (private) the model-properties of the model (the properties in the database).
Then there should be two sections with constances: the query-patterns and the fails.
### query-patterns
The query-patterns are the sql commands that you will use to create your prepared statements. So they can contain parameters that you can fill with the setQueryParameters([ASSOCIATIVE-STRING-ARRAY])-method.
### fails
That you can easely change your fail-messages, we recommend to use constances to define them.