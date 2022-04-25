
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

<img width="1004" alt="Screenshot 2022-04-20 at 10 52 45 PM" src="https://user-images.githubusercontent.com/19653433/165168597-13a31609-c8cf-49f4-9227-153c52835749.png">


https://user-images.githubusercontent.com/19653433/164877977-47b46ddb-123f-4c72-b2fc-184720eafb42.mp4

4. **Implement the POST endpoint to create an establishment**
     * The controller receives the Establishment request body to create a new record using the 'ShouldBindJSON' method. We pass the pointer &establishment in order to bind the data into the Establishment struct defined in the previous step. It will also validate the response status and error (400 Bad Request).

<img width="1039" alt="Screenshot 2022-04-20 at 10 53 11 PM" src="https://user-images.githubusercontent.com/19653433/164363055-3816c298-5c38-45bb-b86b-f71577c8aef5.png">

https://user-images.githubusercontent.com/19653433/165170121-607def0a-dfec-40b8-a064-d8361b14760d.mov


5. **Implement the GET endpoint to search establishment**
     * The controller receives a search index argument to extract the details using db.Where("arg=?").Find(&data_pointer). It searches the given establishment 'ID'.

<img width="1064" alt="Screenshot 2022-04-25 at 4 29 30 PM" src="https://user-images.githubusercontent.com/19653433/165169715-3b766b51-2535-460b-af65-231180e035a8.png">


https://user-images.githubusercontent.com/19653433/165169736-5dd833d3-60b3-4d67-9e45-984992743c41.mov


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

<img width="1102" alt="Screenshot 2022-04-25 at 4 39 49 PM" src="https://user-images.githubusercontent.com/19653433/165171140-7468774a-a209-4840-a51b-e25b0cd87bbf.png">

https://user-images.githubusercontent.com/19653433/165171151-f7f6db3e-60d9-42b7-8515-19f6663c9f90.mov



4. **Implement the POST endpoint to create a User**
     * The controller receives the User request body to create new user data using the 'ShouldBindJSON' method. We pass the pointer &establishment in order to bind the data into the Establishment struct defined in the previous step. It will also validate the response status and error (400 Bad Request). In the handler function, we store the password field of User data in an encrypted way. 

<img width="1100" alt="Screenshot 2022-04-25 at 4 43 27 PM" src="https://user-images.githubusercontent.com/19653433/165171586-a05371fd-c1aa-426f-b7ea-42cbd7934395.png">



https://user-images.githubusercontent.com/19653433/165171601-9d51c4b2-697b-4606-9027-e60faa0340f1.mov


## Reviews
This table handles the list of reviews for all the establishments given by the user

1. The Reviews API endpoints setup follows the same structure as the user in terms of implementation except for a few functionalities. For example: for GET requests, there are two functions. GET request to search reviews with id: Email of the user. This can give more than one object. The second one would be a GET request to search with id: Est_name of the establishment that can result in more than one object in the response as well. 

The Reviews handler also has four functionalities in order to list all reviews, post a review, extract a review for a username and extract a review for an establishment.

1. **GET** request for all the reviews listed for all the establishments and all the users


<img width="1092" alt="Screenshot 2022-04-25 at 4 17 55 PM" src="https://user-images.githubusercontent.com/19653433/165168977-d78be535-5641-4c6d-9f70-3f1d00bd4a40.png">


https://user-images.githubusercontent.com/19653433/165169007-8d56e564-e9a7-4f3b-b782-9a7480688ed8.mov

2. **POST** request to add a new review for an establishment

<img width="1114" alt="Screenshot 2022-04-25 at 4 18 47 PM" src="https://user-images.githubusercontent.com/19653433/165169076-8a7d9f31-1114-49bd-8128-ce1431f79e5e.png">


https://user-images.githubusercontent.com/19653433/165169109-ef51c080-246e-485b-889d-7ab5a378bc1b.mov


3. **GET** request to extract a review given the username
 
<img width="1105" alt="Screenshot 2022-04-25 at 4 20 46 PM" src="https://user-images.githubusercontent.com/19653433/165169211-de09be54-4289-4cfd-8ca4-9a4b24f120a0.png">


https://user-images.githubusercontent.com/19653433/165169187-2026dcde-8441-440b-b51d-3689d3a0d3c5.mov

4. **GET** request to extract a review for an establishment

<img width="1086" alt="Screenshot 2022-04-25 at 4 19 54 PM" src="https://user-images.githubusercontent.com/19653433/165169286-3658c65e-8d18-4553-8542-0784e87ed4dc.png">



https://user-images.githubusercontent.com/19653433/165169306-afb13f28-4a59-47cc-87a4-7ca0415d0578.mov


## Application

Our aim is to build a Yelp clone engine for the UF campus which will allow users to create an account in order to look for suitable dining options and leave a review. To advance the features of our application, we have used the average rating and maximum rating criteria to filter the establishments. When a user tries to fetch details regarding an establishment, they will not only see the average and total rating/reviews for that place but also the last review/rating given to that place. This feature plays an important role and has been very prevalent on several popular platforms such as Airbnb. It increases consumers' trust in a place based on good ratings and more reviews/ratings. 
