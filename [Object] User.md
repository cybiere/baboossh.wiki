The User object is used to represent a user 

Defined in `src/user.py`.

# Attributes

 - `id`: a unique numerical identificator. Available only when the user in saved in the database, else `None`.
 - `name`: the user's login name

# Methods

## Class methods

 - `User.findAll()`: Get a `list` containing all saved Users
 - `User.find(<id>)`: Get the `User` with the id `<id>`, returns `None` if none.
 - `User.findByUsername(<name>)`: Get the `User` with the name `<name>`, returns `None` if none.

## Instance methods

 - `user.__init__(<name>)`: create a User object with the name `<name>`. Retrieve other information from database if existing.
 - `user.save()`: saves the User in the database, update if it already exists or insert and set its new `id` else.

