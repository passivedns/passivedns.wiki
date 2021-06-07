# How to install the project with Docker

A `docker-compose` file is available, to run the components all at once. A few steps are still required.

## Database script

The database needs an initialization script in order to be built. Run the python utility `init.py` to generate this script:
```
$~ pip install pycryptodome
$~ python db/init.py
```

You will be guided through the initialization process. You'll need to specify some configuration, including:
- the administrator account informations (username, mail, password)
- the SMTP settings for mail sending (host, port...)

## Build

### Local

If you don't plan to make the application available for other clients, you don't need further steps before building:
```
$~ docker-compose build
```

### Remote

If you plan to deploy this application on a remote server, you'll need to configure the connection between the FRONT and the API.

By default, the API is exposed on the HOST with port `8080`. You can change this value in the `docker-compose.yml` file.

When building the images, include the IP address of the HOST or its domain name as build argument:
```
$~ docker-compose build --build-arg HOST=http://<HOST_ADDRESS>:<PORT_EXPOSED>
```
`HOST_ADDRESS` being the IP or the domain name of the host, `PORT_EXPOSED` being the port exposed by the API.

## Run

Edit the `env/db.env` file and change the `root` password for the database.
```
ARANGO_ROOT_PASSWORD=<password>
```

Edit the `env/api.env` file. You need to change the `ARANGO_PASSWORD` with the credential you set up previously. Change the `JWT_KEY`. Set the `DB_HOST` with the value `http://db:8529`.
```
ARANGO_USERNAME=passive_dns_user
ARANGO_PASSWORD=<db_password>
JWT_SECRET_KEY=<jwt_key>
DB_HOST=http://db:8529
DEBUG=0
```

Finally, you can run the entire project:
```
$~ docker-compose up
```

By default, the application interface is available on the HOST with port `8081`. As for the API, you can change this value in the `docker-compose.yml` file.

