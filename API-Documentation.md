# Documentation

## Establishments

1. Create our Establishment data structure. Each field in the struct after its declaration is followed by a tag 'json:"xxx"' where 'xxx' is the column name in the table. The purpose is to let the API know the link between the JSON field and the field in the Establishment Struct also known as JSON Serialization of the API.
2. Started with the creation of a router [gin.New()] and then we use GET method to register the route along with the request handler function followed by Run() in the end. 
3. **Implement the GET endpoint to list/get establishments**
     * The controller writes the response back to the client using c.JSON and returns the JSON message with all the fields that are used as API input response for Frontend. 
4. **Implement the POST endpoint to create an establishment**
     * The controller receives the Establishment request body to create a new record using the 'ShouldBindJSON' method. We pass the pointer &establishment in order to bind the data into the Establishment struct defined in the previous step. It will also validate the response status and error (400 Bad Request).




## Users


## Reviews

