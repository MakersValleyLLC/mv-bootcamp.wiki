This page contains the documentation of the _version 1.0_ APIs created to manage simplea CRUD actions on the DB USERS

## CREATE USER (Insert User into Users DB)
**POST** bootcamp.mv/api/users/create/user
_Request:_ mail (string) , password (string).
If the user is created properly returs **user created**

## SHOW
**GET** bootcamp.mv/api/users/show/{id}
Reeds/Returns user's ID information
If the ID is not in the Database returns: **not found**

## UPDATE
**PUT** bootcamp.mv/api/users/update/{id}
Receives a request with (first_name, last_name, email) in JSON to update the user's ID information in the Database
returns "**user updated!**"

## DELETE
**GET** bootcamp.mv/api/users/delete/{id}
Destroy the information of the User's ID in the Database
returns a confermation message "**user deleted**

## LOGIN
**POST** bootcamp.mv/api/users/login
requests: mail and password
returns a confermation token 

## LOGOUT
**GET** bootcamp.mv/api/users/logout
returns a confermation message "**logged out**



