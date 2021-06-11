# How to install the project with Docker

A `docker-compose` file is available, to run the components all at once. A few steps are still required.

## Initialization script

The images need configured environments in order to be run. Those are stored in the `env/` folder.

The python utility `db/init.py` allows you to configure those environment in an interactive way.
```
$~ pip install pycryptodome
$~ python db/init.py
```

You will be guided through the initialization process. You'll need to specify some configuration, including:
- the database setup
- the administrator account informations (username, mail, password)
- the SMTP settings for the default mail channel (host, port...)
- the scheduler setup
...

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

You can run the entire project:
```
$~ docker-compose up
```

By default, the application interface is available on the HOST with port `8081`. As for the API, you can change this value in the `docker-compose.yml` file.

