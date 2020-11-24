# Backend Demo

## Some Context (VIDEO DEMO IS AT BOTTOM OF PAGE)

### What we implemented:

**POST** `/users`:
- Create a new user in the database
  - Validate request body

**GET** `/users`:
- Retrieve all users in the database

**GET** `/users/:userId`:
- Retrieve a user in the database by id
  - Check if the user exists

**PUT** `/users/:userId`:
- Update a user entry in the database by id
  - Check if the user exists
  - Update user accordingly

**DELETE** `/users/:userId`:
- Delete a user entry in the database by id
  - Check if the user exists
  - Delete user

## Code Implementation Links:

* [Server](https://github.com/FaizChishtie/pillpal/tree/master/server)
* [Routing](https://github.com/FaizChishtie/pillpal/blob/master/server/app/routes/user.routes.js)
* [Controller](https://github.com/FaizChishtie/pillpal/blob/master/server/app/controllers/user.controller.js)
* [Model](https://github.com/FaizChishtie/pillpal/blob/master/server/app/models/user.model.js)

## Video Demo (through Postman)

REST API demo through Postman showing:

- GET
- PUT
- POST
- DELETE

Through API endpoints.

# [VIDEO](https://drive.google.com/file/d/1upq75QZq19UguOSTEBOPzecky7XgfimU/view?usp=sharing) 

> Note: Video will only be available to those signed in to their uOttawa accounts