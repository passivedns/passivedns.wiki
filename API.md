The API is an interface used to access the database programmatically. It uses the REST architecture and MVC oriented.

The full documentation of the controllers is public on [Postman](https://documenter.getpostman.com/view/7424587/Tz5iC25e).

## Roles

Some endpoints can only be accessed by the administrator.

## Registration

The admin has full control over the user registration. In order to register, the new user must either:
- **send a request**. The admin will then accept or cancel the registration.
- **being invited by the admin**. The user will receive a mail, allowing him to register.

## Authentication

The users are authenticated to the API using the [JWT](https://jwt.io/) technology.


