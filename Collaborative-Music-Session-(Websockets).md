# Introduction

This project implements a websocket-based service using java. The server transfers the abcNotation between clients so that they can work on the same music piece at the same time.

The server uses the servlet stack from the spring boot framework to. 

# Running the server and client

To start the server, run the following command:

```console
./mvnw spring-boot:run
```

To start the client, run the following command:

```console
python -m http.server 5050
```

The port of the server can be changed in the application.properties file inside the resources folder