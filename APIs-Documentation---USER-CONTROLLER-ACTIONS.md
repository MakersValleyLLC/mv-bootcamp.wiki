This page contains the documentation of the _version 1.0_ APIs created to manage simplea CRUD actions on the DB USERS

## CREATE USER (Insert User into Users DB)
**Type:** POST

**Endpoint:** bootcamp.mv/api/users/create/user

**Request:** first_name (string), last_name(string), mail (string unique) , password (string min: 6 chars).

**Returns:**   **"400 - error json"** if Request is wrong || **"User Created"** message if correct.

## SHOW (Shows User Information)

**Type:** GET

**Endpoint:** bootcamp.mv/api/users/show/{id}

**Request:** User's ID (integer)

**Returns:**   **"ID not found"** if the ID is not in the DB || **"User Information Object"** if correct.

## UPDATE

**Type:** PUT

**Endpoint:** bootcamp.mv/api/users/update/{id}

**Request:** first_name (string),last_name(string),e-mail(string) to be used to update the DB

**Returns:**   **"ID not found"** if the ID is not in the DB || **" 400 Json Error "** if the request is wrong || **" User Updated"** if runs successufully.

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
redirects to /home



