This page contains the documentation of the _version 1.0_ APIs created to manage simplea CRUD actions on the DB USERS

## CREATE USER (Insert User into Users DB)
**Type:** POST

**Endpoint:** bootcamp.mv/api/users/create/user

**Request:** first_name (string), last_name(string), mail (string unique) , password (string min: 6 chars).

**Returns:**   **"400 - error json"** if Request is wrong || **"User Created"** message if correct.

## SHOW (Shows User Information)

**Type:** GET

**Endpoint:** bootcamp.mv/api/users/show/{id}

**Request:** --

**Returns:**   **"ID not found"** if the ID is not in the DB || **"User Information Object"** if correct.

## UPDATE

**Type:** PUT

**Endpoint:** bootcamp.mv/api/users/update/{id}

**Request:** first_name (string),last_name(string),e-mail(string) to be used to update the DB

**Returns:**   **"ID not found"** if the ID is not in the DB || **" 400 Json Error "** if the request is wrong || 

**" User Updated"** if runs successfully.

## DELETE
**Type:** GET

**Endpoint:** bootcamp.mv/api/users/delete/{id}

**Request:** --

**Returns:**   **"ID not found"** if the ID is not in the DB || **" User Deleted"** if runs successfully.

## LOGIN

**Type:** POST

**Endpoint:** bootcamp.mv/api/users/login

**Request:** e-mail (string) and password (string)

**Returns:**   **"Error from data typed"** if the request is wrong || **" E-mail not registered "** if the e-mail is not in the DB. || **access_token** object and **user information object** if runs successfully



## LOGOUT
**GET** bootcamp.mv/api/users/logout
redirects to /home



