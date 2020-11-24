Welcome to the CoatRack Wiki!

# If you want to try CoatRack

Go to [CoatRack.eu](https://coatrack.eu)

# What is CoatRack?

CoatRack is an API gateway management framework that supports:

- Monitoring APIs calls
- Authentication/Authorization of API calls
- Monetization of APIs

CoatRack consists of:

- Distributed, lightweight API gateways 
- A centralized web application to generate and manage the API gateways.

# Architecture Overview

The following figure shows a typical architecture. The calls to a software service API are routed and logged by a custom CoatRack Gateway, which can be install in the service provider's local network. Configuration and statistics are accessible via the CoatRack website.

![CoatRack architecture overview](https://coatrack.eu/images/coatrack-architecture-overview.png)

# Guidelines

* [Developer guidelines](CoatRack-Developer-Guidelines)

## Installation

Requirements:

* JRE 11
* Postgres database
* Apache
* Cerbot
* Git account
* email and mail server 
* The installation is based on Ubuntu 18

### From source code

`wget https://github.com/coatrack/coatrack/archive/1.1.0.zip`
`unzip 1.1.0.zip`
`mvn clean install -Dygg.mail.sender.user=[mail account, ex: pepe@gmail.com] -Dygg.mail.sender.password=[mail account password,ex:pepe1234]`

### Launch

If you build from source

`java -jar spring-boot/admin/target/coatrack-admin-1.2.0.jar`

### How to generate an standalone deployment

### How to retrieve certificates

It is important to keep free the port 80. In our case, we have to disable apache2

sudo certbot certonly --standalone --preferred-challenges http -d coatrack.eu


`openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out keystore.p12 -name tomcat -CAfile chain.pem -caname root`
