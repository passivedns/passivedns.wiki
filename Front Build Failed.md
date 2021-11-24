node.js has changed and the new version has been modified concerned the packages and openssl. 

So the best way, for moment, it's to freeze the version of node.js in front/Dockerfile before the build.


```FROM node:16.10.0 as build-stage ```
