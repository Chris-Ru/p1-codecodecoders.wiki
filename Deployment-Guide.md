# Deployment Guide  -  Instruction on purchasing and setting up a Raspberry Pi (RPi)

## Instruction on purchasing and setting up a Raspberry Pi (RPi)
<details>
  <summary>Click for Raspberry Pi 4 purchase!</summary>

### RPi recommended specs

* Raspberry Pi 4 4GB Model B with 1.5GHz 64-bit quad-core CPU (4GB RAM)
* 32GB Samsung EVO+ Micro SD Card (Class 10) Pre-loaded with NOOBS, USB MicroSD Card Reader
* Raspberry Pi 4 Case
* 3.5A USB-C Raspberry Pi 4 Power Supply (US Plug)
* USB-C PiSwitch (On/Off Power Switch for Raspberry Pi 4)(OPTIONAL)
* Micro HDMI to Full HDMI Cable
Purchase Notes:  Keyboard, Mouse, Monitor are optional.  RPi advantages over AWS: 1. One time cost  2. All kinds of tinker projects in IOT realm can be performed using GPIO pins.  As for purchase options, CanaKit (my prefered) has options on Amazon that meet the bulleted list of requirements.

### [RPi 4 Full Kit](https://www.amazon.com/CanaKit-Raspberry-Starter-PRO-Kit/dp/B08QQ5KY1J/ref=sr_1_6?keywords=raspberry+pi+4&qid=1638205425&sr=8-6)
</details>

<details>
  <summary>Click for Raspberry Pi 4 OS and Software!</summary>
RPi OS deployment preparation: RPi with NOOBS installed on SSD is very simple.  At boot select Raspberry Pi OS and you are on your way.  Since this will be private IP host on your home network, ultimately Port Forwarding is required to make your machine visible to the Internet.

VNC Viewer can connect to the RPi for desktop display wirelessly. This is a full desktop remote display tool, whereas SSH is a terminal only option.  RealVNC lets you share full desktop with others(this is limited if you are using a free account). If you boot/reboot RPi, you need a monitor connected at reboot to maintain VNC screen share functionality, unless you have already set it to automatically set resolution when turned back on. This allows for the RPi to stay headless despite it being restarted or powered back on after losing power.

</details>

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

## Clone, build and test Java Web Application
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
```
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

### Test the configuration to make sure there are no errors:

$ sudo ln -s /etc/nginx/sites-available/p1-codecodecoders /etc/nginx/sites-enabled

$ sudo nginx -t

### If there are no errors, restart NGINX so the changes take effect:

$ sudo systemctl restart nginx

## Prepare Internet to route to Nginx server
<details>
  <summary>Goto freenom.com and register your public IP Address to a Domain!</summary>

```diff
- Domain and Public IP Address match your nginx configuration files 
+ REPLACE freenom config with your-domain and your-public-ip, make one or more a records for each project
```

#### This illustration shows configuration of A records within the domain
<img src="https://github.com/Chris-Ru/p1-codecodecoders/blob/master/src/main/resources/static/images/freenom.png">
</details>


<details>
  <summary>Port Forward your public IP address access to your Nginx/RPi server!</summary>

```diff
- Your Public IP Address needs to connect to your host on Private IP network through Port Forwarding 
+ PROCESS will vary on every home network, but basic premis is to Port forward external port 80 to your Private Host (aka RPi) on internal port 80
```

#### This illustration shows configuration of HTTP, as well as some other common service to access a Private IP host computer through port forwarding.  It is always recommended to minimize access points from internet to your home network.
<img src="https://github.com/Chris-Ru/p1-codecodecoders/blob/master/src/main/resources/static/images/portforward.png" width="600">
</details>
