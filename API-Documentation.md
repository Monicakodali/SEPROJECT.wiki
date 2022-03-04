# Documentation

## Establishments

1. Create our Establishment data structure. Each field in the struct after its declaration is followed by a tag 'json:"xxx"' where 'xxx' is the column name in the table. The purpose is to let the API know the link between JSON field and the field in the Establishment Struct also known as JSON Serialization of the API.
2. **Implement the POST endpoint to create an establishment**
     * This handler will need to receive the request body in order to create a new book and we do this by using the c.ShouldBindJSON
      method and passing the pointer &book to it to bind the data body into our struct.Also note that the c.ShouldBindJSON will validate      the request body and return the error if there is any validation problem. And we will handle it to 
return with 400 Bad Request status and our error message.



## Users


## Reviews

