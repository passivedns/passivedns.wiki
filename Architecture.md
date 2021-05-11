The Passive DNS application is a Web application. It follows the basic architecture of microservices:

*schema*

The application is basically composed of 3 components:
- **the database**: it stores the domain names and their resolution
- **the API backend**: it allows external access to the database, and provides authentication
- **the webpage frontend**: it provides a basic graphical interface to the users and to the administrator of the application

