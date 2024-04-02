# Deployment Guide  -  Instruction on purchasing and setting up a Raspberry Pi (RPi)

## Setting up Java Web Application
<details>
  <summary>Java setup, Maven build and Runtime Test!</summary>

Java is two pieces (JDK and JRE), both parts are needed in order to run and build 
```
$ sudo apt update
$ sudo apt upgrade
```
  
Install Java Runtime Environment
```
$ sudo apt install default-jre
$ java -version
```
  
Install Java Development Kit
```
$ sudo apt install default-jdk
$ javac -version
```

Maven is required to build project
```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install maven
$ mvn -version
```

### If one of these aren't working or installing properly, check that your linux OS is up-to-date
</details>

<details>
  <summary>Clone, build and test Java Web Application</summary>

```
$ cd
$ git clone https://github.com/chris-ru/p1-codecodecoders.git
$ cd p1-codecodecoders
$ sudo mvn package
```

Run your java project, after test ctl-C to stop service
```
$ cd
$ java -jar p1-codecodecoders/target/csa-0.0.1-SNAPSHOT.jar
```
  
Test on localhost browser
```
localhost:8080
```
</details>

## Prepare Java Web Application for Internet access
<details>
  <summary>Establish a service to enable Java Web Application to always run on Server!</summary>

To run and start application automatically it will require a the JAR file from previous step to run from a .service file. 
In this service file we are providing details of the java runtime service: 
* start after “network.target” has been started
* the ExecStart is the same as command you validated to executes JAR

Create a 'service' file as administratr: 
* sudo nano <filename> 
* change p1-codecodecoders reference or jar file name as applicable to your project
* replace User=pi with User=ubuntu if applicable

File is located at /etc/systemd/system/p1-codecodecoders.service. 
```
[Unit]
Description=Java
After=network.target

[Service]
User=ubuntu
Restart=always
ExecStart=java -jar /home/ubuntu/p1-codecodecoders/target/csa-0.0.1-SNAPSHOT.jar

[Install]
WantedBy=multi-user.target 
```    

Run and enable your service file
```
$ sudo systemctl start p1-codecodecoders
$ systemctl status p1-codecodecoders
```


If succesfull, enable your service file to be persistant on machine
```
$ sudo systemctl enable p1-codecodecoders

```
</details>


<details>
  <summary>Enable Nginx to retrieve Java Web Application on external request (Reverse Proxy)!</summary>

File is located at /etc/nginx/sites-available/p1-codecodecoders 
```nginx
server {
    listen 80;
    server_name p1-codecodecoders.cf;

    location / {
        proxy_pass http://localhost:8080;
    }
}
```
Test the configuration to make sure there are no errors:

    $ sudo ln -s /etc/nginx/sites-available/p1-codecodecoders /etc/nginx/sites-enabled
    $ sudo nginx -t

If there are no errors, restart NGINX so the changes take effect:

    $ sudo systemctl restart nginx
  
</details>
