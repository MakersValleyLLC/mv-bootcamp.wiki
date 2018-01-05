## GET
**show** bootcamp.mv/users/show/{id}
Returns user's ID information

## GET
**EDIT** bootcamp.mv/users/edit
Routes the user to an edit-form view (receive the id of the user)
returns "not found" if the ID is not in the DB

## PUT
**UPDATE** bootcamp.mv/users/update
Receives a request with (first_name, last_name, email) to update the user's ID information in the Database

## GET
**EDIT** bootcamp.mv/users/delete/{id}
Destroy the information of the User's ID in the Database
returns a confermation message



