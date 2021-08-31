
# How to install CoatRack on your own server

## Requirements:

* JRE 11
* Postgres database
* Apache
* Cerbot
* Git account
* email and mail server 
* The installation is based on Ubuntu 18

## From source code

`wget https://github.com/coatrack/coatrack/archive/refs/tags/1.6.0.zip`

`unzip 1.6.0.zip`

`mvn clean install -Dygg.mail.sender.user=[mail account, ex: pepe@gmail.com] -Dygg.mail.sender.password=[mail account password,ex:pepe1234]`

## Launch

If you build from source

`java -jar spring-boot/admin/target/coatrack-admin-1.2.0.jar`

## How to generate an standalone deployment

[in progress]

## How to retrieve certificates

It is important to **keep free the port 80**. In our case, we have to disable apache2

`sudo certbot certonly --standalone --preferred-challenges http -d coatrack.eu`


`openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out keystore.p12 -name tomcat -CAfile chain.pem -caname root`
