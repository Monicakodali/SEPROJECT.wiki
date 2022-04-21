
***
# Getting Started
This document explains the backend infrastructure of the project. Using Gorm and SQLite3, we set up a database model to store key information to serve the frontend scripts. The database is constructed based on the Entity-Relation Model below.


![ ER Model](https://github.com/Monicakodali/SEPROJECT/blob/main/Sprints/Sprint3/ER_model.jpeg)

## Establishments
As mentioned in the model above, there are three main entities in the infrastructure namely Establishment, User and Review. User object stores the details of their accounts that uses Review objects to leave reviews and ratings for an Establishment object. 
This table contains a list of food courts and restaurants around the campus area.
It serves as the sub table table for the UFDining parent table justifying the ER depicted in the above model.

1. Create our Establishment data structure. Each field in the struct after its declaration is followed by a tag 'json:"xxx"' where 'xxx' is the column name in the table. The purpose is to let the API know the link between the JSON field and the field in the Establishment Struct also known as JSON Serialization of the API.
2. Started with the creation of a router [gin.New()] and then we use the GET method to register the route along with the request handler function followed by Run() in the end. 
3. **Implement the GET endpoint to list/get all establishments**
     * The controller writes the response back to the client using c.JSON and returns the JSON message with all the fields that are used as API input response for Frontend. 


<img width="1004" alt="Screenshot 2022-04-20 at 10 52 45 PM" src="https://user-images.githubusercontent.com/19653433/164363425-3583f0e6-82a2-44b0-ab7f-7e1b1c9221f8.png">



4. **Implement the POST endpoint to create an establishment**
     * The controller receives the Establishment request body to create a new record using the 'ShouldBindJSON' method. We pass the pointer &establishment in order to bind the data into the Establishment struct defined in the previous step. It will also validate the response status and error (400 Bad Request).

<img width="1039" alt="Screenshot 2022-04-20 at 10 53 11 PM" src="https://user-images.githubusercontent.com/19653433/164363055-3816c298-5c38-45bb-b86b-f71577c8aef5.png">

5. **Implement the GET endpoint to search establishment**
     * The controller receives a search index argument to extract the details using db.Where("arg=?").Find(&data_pointer). It searches the given establishment 'ID'.
6. **Implement the DELETE endpoint**
     * The controller gets the parameters of the path from the URL requested that uses ': id' in the path. The handler uses the Param("id") field of Gin context. The desired element is deleted and the client gets the response '204 No Content'.

For GET requests we can put the URL in the browser and see the response but for the PUT we have used VSCode Extension called REST Client.

## Users
This table contains the credentials of all the users signed into the system.

1. Create our User data structure. Similar to the Establishment structure, each field in the struct after its declaration is followed by a tag 'json:"xxx"' where 'xxx' is the column name in the table. The purpose is to let the API know the link between the JSON field and the field in the Establishment Struct also known as JSON Serialization of the API.
2. The creation of a router with gin.New() till its route registration and handler function request is common for all (Establishment, User, Reviews).
3. The Implementation of GET, POST and DELETE endpoints is also similar for all of them except for a few more functionalities in User and Reviews as per the project requirement. 
3. **Implement the GET endpoint to list/get all Users**
     * The controller writes the response back to the client using c.JSON and returns the JSON message with all the fields that are used as API input response for Frontend. 
4. **Implement the POST endpoint to create a User**
     * The controller receives the User request body to create new user data using the 'ShouldBindJSON' method. We pass the pointer &establishment in order to bind the data into the Establishment struct defined in the previous step. It will also validate the response status and error (400 Bad Request). In the handler function, we store the password field of User data in an encrypted way. 

## Reviews
This table handles the list of reviews for all the establishments given by the user

1. The Reviews API endpoints setup follows the same structure as the user in terms of implementation except for a few functionalities. For example: for GET requests, there are two functions. GET request to search reviews with id: Email of the user. This can give more than one object. The second one would be a GET request to search with id: Est_name of the establishment that can result in more than one object in the response as well. 

## Application

Our aim is to build a Yelp clone engine for the UF campus which will allow users to create an account in order to look for suitable dining options and leave a review. To advance the features of our application, we have used the average rating and maximum rating criteria to filter the establishments. When a user tries to fetch details regarding an establishment, they will not only see the average and total rating/reviews for that place but also the last review/rating given to that place. This feature plays an important role and has been very prevalent on several popular platforms such as Airbnb. It increases consumers' trust in a place based on good ratings and more reviews/ratings. 
