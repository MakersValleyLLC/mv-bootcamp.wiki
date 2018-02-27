This page contains the documentation of the _version 1.0_ APIs created to manage simplea CRUD actions on the DB USERS

## CREATE USER (Insert User into Users DB)
**Type:** POST

**Endpoint:** bootcamp.mv/api/users/create/user

**Request:** first_name (string), last_name(string), email (string unique) , password (string min: 6 chars).

**Returns:**   **"400 - error json"** if Request is wrong || **"User Created"** message if correct.

## SHOW (Shows User Information)

**Type:** POST

**Endpoint:** bootcamp.mv/api/users/show

**Request:** access_token

**Returns:**   **"NOT ALLOWED"** if the Token is not in the DB || **"User Information Object"** if correct.

## UPDATE

**Type:** PUT

**Endpoint:** bootcamp.mv/api/users/update/

**Request:** first_name (string),last_name(string),email(string),access-token (string)

**Returns:**   **"NOT ALLOWED"** if the TOKEN is not in the DB || **" 400 Json Error "** if the request is wrong || 

**" User Updated"** if runs successfully.

## DELETE
**Type:** POST

**Endpoint:** bootcamp.mv/api/users/delete

**Request:** access_token (string)

**Returns:**   **"NOT ALLOWED"** if the TOKEN is not in the DB || **" User Deleted"** if runs successfully.

## LOGIN

**Type:** POST

**Endpoint:** bootcamp.mv/api/users/login

**Request:** email (string) , password (string)

**Returns:**   **"Error from data typed"** if the request is wrong || **" E-mail not registered "** if the e-mail is not in the DB. || **access_token** object and **user information object** if runs successfully



## LOGOUT

**Type:** POST

**Endpoint:** bootcamp.mv/api/users/logout

**Request:** access_token(string)

**Returns:**   **"NOT ALLOWED"** if the Token is not in the DB || **" Logged Out"** if the token is deleted successfully

## Invitation E-mail

**Type:** POST

**Endpoint:** bootcamp.mv/api/mail/invite_email

**Request:** e-mail address where to send the e.mail

**Returns:**   OK: e-mail sent

## Sign-up Email

**Type:** POST

**Endpoint:** bootcamp.mv/api/mail/signup_email

**Request:** e-mail address where to send the e.mail

**Returns:**   OK: e-mail sent



