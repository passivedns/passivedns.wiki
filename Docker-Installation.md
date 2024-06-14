# How to install the project with Docker

A `docker-compose` and a `docker-compose-dev` file is available, to run the components all at once. A few steps are still required.

## Initialization script

The images need configured environments in order to be run. 
You can set them up in the `docker-compose-dev.yml`.

## Build

### Development

If you want to improve or debug the application, you can follow these steps to access a development environment:
First build and run the application (the front will not start, as intended):
```
$~ docker-compose -f docker-compose-dev.yml build
$~ docker-compose -f docker-compose-dev.yml run
```

You need to create a first admin user in order to be able to access the web app:
Then either by docker CLI or using Docker Desktop, head into the `exec` of the api container:
```
$~ bash
$~ /docker-entrypoint.sh create-user [USERNAME] [PASSWORD] [EMAIL] --admin
```
Replacing each [] with you credentials.

Then either by docker CLI or using Docker Desktop, head into the `exec` of the front container:
```
$~ npm install
$~ npm run dev
```

You can access the app using `http://localhost:8081/`
Once you are logged in, you can setup the default channel, create new channels, invite new users or setup a scheduler.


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

