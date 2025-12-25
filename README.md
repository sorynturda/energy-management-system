# Energy Management System

A distributed energy management system designed to monitor and manage smart device energy consumption in real-time. The application is built using a microservices architecture, ensuring scalability and modularity.

## Key Features
- **User & Device Management**: Secure administration of users and smart devices using Spring Boot microservices.
- **Device Data Simulator**: Generates synthetic smart meter data to simulate real-world usage patterns.
- **Real-time Monitoring**: Processes incoming sensor data via RabbitMQ and pushes live updates to the frontend using WebSockets.
- **Event-Based Synchronization**: Ensures data consistency across microservices using asynchronous messaging.
- **Hourly Energy Computation**: Aggregates sensor data into hourly consumption totals for historical analysis.
- **Secure Communication**: JWT-based authentication and secure inter-service communication.

## Tech Stack
- **Backend**: Java Spring Boot (User, Device, Auth Services), Python FastAPI (Monitoring Service)
- **Frontend**: Vanilla JavaScript, HTML, CSS
- **Database**: PostgreSQL (separate instances for each service)
- **Messaging**: RabbitMQ
- **Infrastructure**: Docker, Docker Compose, Nginx

## In order to run the application, docker must be installed on the machine
```sh
$ docker compose up -d --build # this command automatically builds the docker images
                               # and keep the containers running in detatched mode
```

## To simulate the energy consumption of the devices, run the following command:
```sh
$ python ./data_simulator/main.py
```

### generate a public - private key for auth-service (in the same folder where application.properties is located)

```sh
$ openssl genrsa -out app.key 2048
```

### extract the public key (for JWT)

```sh
$ openssl rsa -in app.key -pubout > app.pub
```

### generate certificate (CA for ssl)

```sh
$ openssl req -x509 -key nginx.key -out site.crt -days 365
```

