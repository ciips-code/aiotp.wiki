# **Architecture**
All in One Platform have two independent modules:
* Clinical Record Module based on OpenEMR that allows the administration of user profiles, patient management, appointment management, clinical notes and other structured clinical forms, and problem management with CIE-11 coding.
* Telehealth Module based on Laravel and Jitsi that allows teleconsultations, file sharing between providers and patients, and registration of clinical notes. The data recorded in the virtual encounter can be shared with the Clinical Record Module or any other system through an API.
When a "telemedicine" type appointment is booked, the Clinical Record Module communicates with the Telehealth Module through a Laravel-based API, which records
the virtual encounter data and generates a set of secret URLs for the admission of the provider and the patient.
Laravel offers security to the module preventing malicious users from connecting to a teleconsultation. It also limits the times of use of the Jitsi service to avoid indiscriminate use of the platform. When certain events occur, such as the connection of the professional, the patient, or the end of the virtual encounter; the medical history module is informed through notifications via HTTP. When the medical history module receives the notification of the end of the virtual encounter, it recovers the data and integrates them with the rest of the clinical notes. The data to recover are the connection times, the medical notes, chats and the sharing files.

# **Tecnical characteristics**
The following features are required:
* 100% FOSS software.
* Software compatible with PHP 8.1 and higher.
* Medical history platform based on OpenEMR 7.0.
* Telehealth platform based on Laravel 9.19 and Jitsi stable-7648-4.
* Standalone	docker-compose	compatible	modules	for	quick	and	easy deployment.

# **Installation Requirements**
At least a 2-core server or 4-core VPS with 2 GB of RAM and 10 GB of disk space is required.
Variable requirements according to the number of concurrent users and the provider's terms of service.
If a single server is used, it is recommended to use docker to isolate the modules.
It is also recommended to have a manageable domain to be able to assign a subdomain to each component of the software.

# **Overview**
The solution was designed as a platform with two independent modules that can be implemented separately and integrated into the country's existing system. 
One module is an electronic clinical record with schedules management, patient index and structured clinical documents like SOAP and vital signs register. And the other module is the telehealth component that allows remote connection between health providers and patients with a clinical notes register and the capacity to exchange attached documents.
The aim of this document is to guide the deployment process of the Clinical Record and Telehealth modules on a single server. It is assumed as a precondition that the technical team have basic knowledge of docker and docker-compose.
More information: https://docs.docker.com/

# **Getting Started*
## **Set-up Considerations**
* A server or VPS with 2 or 4 cores, 2 GB of RAM.
  - These requirements will scale depending on the number of concurrent users.
* A domain with 3 subdomains pointing to the IP of the server.

# **Deployment Process**
In this guide, an Ubuntu-based server is taken with docker, docker-compose and git already installed as the scenario. 
At the same time, the relevant security measures were taken.
The user that will be used will be ubuntu.
The open ports on the server are:
* TCP
  - 22 (ssh, if it necessary)
  - 80 (HTTP)
  - 443 (https)
* UDP
  - 10000 (Jitsi video bridge, in case of installing a telehealth module)
A reverse proxy based on Nginx Proxy Manager is used that routes the traffic based on the requested domain since multiple modules require HTTP and HTTPS ports
The following diagram shows the structure of the deployed solution.

<p align="center"> 
<img src="![image](https://github.com/ciips-code/aiotp/assets/94637812/feebcae2-215b-442a-91c3-8c1f57b95085)" width="75%" alt="Descripción de la imagen">
</p>

Unless only one user is maintaining the solution it is recommended that it not be a home directory.
/opt/ops directory will be used in this guide.
We create them and assign the necessary permissions.
In this guide, we use ubuntu group. However, you can create another group for better permission control. 

´´´
cd /opt
mkdir ops
sudo chown -R ubuntu: ubuntu ops
cd ops
´´´
## **Telehealth Module Deployment**
Telehealth Module has two sub-modules:
* Backend Sub-module: based on Jitsi and gives the videoconference service.
* Laravel-based Frontend Sub-module: provides security, control and extra features to the telehealth module.
### **Frontend sub-module**
The first step is to clone the module repository into a new directory name telehealth.
´´´
git clone https://github.com/ciips-code/ciips-telesalud.git telehealth
cd /opt/ops
telehealth cd
Then, a copy of the .env.example file is made called .env
cp .env.example .env
With a text editor, the .env file is edited
nano .env

´´´
Inside this file are line comments that must be customized as detailed below.

* **WEB_LISTEN_PORT:** The port that will listen to HTTP requests, according to the diagram, the port will be 31080
* **WEB_HTTPS_LISTEN_PORT:** Port that will listen to HTTPS, in this deployment it will not be used; however by convention 31443 must be used.
* **DB_LISTEN_PORT:** Port to connect to the MySQL database of the module, for security it must be protected from the outside and then it can be omitted. By convention 31006 should be used.
* **portaldepacientes.com** will be used as the main domain, and this sub-module will use the vc subdomain. Therefore, the value of the field in this guide will be https://vc.portaldepacientes.com.
* **LANGUAGE:** Language of the module, the accepted values is es and en.
* **TIMEZONE:** Time zone, the possible values can be consulted at https://www.php.net/manual/en/timezones.php
* **NOTIFICATION_URL:** A URL for the OpenEMR endpoint that will receive notifications about changes in the tele-encounter. For this guide it will be https://demo.portaldepacientes.com/endpoint
* **NOTIFICATION_TOKEN:** In case the endpoint requires security, the token is established.
* **DB_DATABASE:** Name of the database schema, modifying it is optional.
* **DB_USERNAME:** Database user name that the sub-module will use, modifying it is optional.
* **DB_PASSWORD:** Database password, use a strong key.
* **JITSI_PROVIDER:** The frontend sub-module has the possibility to work with the locally hosted backend sub-module or with the public Jitsi instance, for security reasons this last option is not recommended. Possible values are jitsi to use the public instance or self to use an instance you host.
* **JITSI_BASE_URL:** base URL of the backend sub-module, for this guide https://vcbknd.portaldepacientes.com/ will be used
* **JITSI_APP_ID:** Jitsi integration identifier must match the value configured in JWT_APP_ID in the Jitsi configuration. Telehealth will be used for this guidance
* **JITSI_APP_SECRET:** Jitsi integration secret token, must match the value configured in JWT_APP_SECRET in the Jitsi configuration. OafDjrVt8r will be used for this guide. It is recommended to use a strong password.

Edit the docker-compose.yml file. Change the MySQL root password on line 30.
HTTPS will not be used internally in this deployment, however, a certificate and key must be created to avoid errors in the sub-module. To do this, the following command must be executed. It will ask you some questions, which can be omitted by pressing enter.
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout docker-config/cert.key -out docker-config/cert.crt
```
The sub-module must be run with the command docker-compose up -d. The first time it is run this process will take a few minutes.
Once it has been executed, a series of commands must be executed. These commands should only be executed the first time the sub-module is raised:
```
docker-compose exec app composer install. To install sub-module dependencies
docker-compose exec app php artisan key:generate. To generate a unique key.
docker-compose exec app php artisan migrate. To create the database structure.
docker-compose exec app php artisan token:issue. To the creation of an API access token, the resulting value must be configured in the OpenEMR .env file. You need to save it for later.
```
### **Backend sub-module**
This sub-module is located in the jitsi-docker directory
```
cd jitsi-docker
.env.example file should be made called .env
cp .env.example .env
```


```
```
```
```




<p align="center"> 
<img src="![image](https://github.com/ciips-code/aiotp/assets/94637812/feebcae2-215b-442a-91c3-8c1f57b95085)" width="75%" alt="Descripción de la imagen">
</p>

<p align="center"> 
<img src="![image](https://github.com/ciips-code/aiotp/assets/94637812/feebcae2-215b-442a-91c3-8c1f57b95085)" width="75%" alt="Descripción de la imagen">
</p>




