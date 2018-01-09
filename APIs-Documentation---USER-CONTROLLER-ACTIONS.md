This page contains the documentation of the _version 1.0_ APIs created to manage simplea CRUD actions on the DB USERS

## CREATE USER (Insert User into Users DB)
**GET** bootcamp.mv/api/users/create/user
_Request:_ mail (string) , password (string).
If the user is created properly returs **user created**

## SHOW
**GET** bootcamp.mv/api/users/show/{id}
Reeds/Returns user's ID information
If the ID is not in the Database returns: **not found**

## EDIT
**GET** bootcamp.mv/api/users/edit
Routes the user to an edit-form view (receive the id of the user)
returns "**not found"** if the ID is not in the DB

## UPDATE
**PUT** bootcamp.mv/api/users/update/{id}
Receives a request with (first_name, last_name, email) in JSON to update the user's ID information in the Database
returns "**user updated!**"

## DELETE
**GET** bootcamp.mv/api/users/delete/{id}
Destroy the information of the User's ID in the Database
returns a confermation message "**user deleted**



