# **All In One Telehealth Platform**

- [Introduction](#Introduction)
- [Open Source Components. Definition and advantages](#Open-Source-Components.-Definition-and-advantages)
- [Chosen solutions](#Chosen-solutions)
- [Privacy Policy](#Privacy-Policy)
- [Security and Encryption](#Security-and-Encryption)
- [Standards and Best Practices](#Standards-and-Best-Practices)
- [All In One Telehealth Platform- technical choices](#All-In-One-Telehealth-Platform-technical-choices)
- [Architecture](#Architecture)
- [Tecnical characteristics](#Tecnical-characteristics)
  - [Installation Requirements](#Installation-Requirements)
  - [Overview](#Overview)
  - [Getting Started](#Getting-Started)
- [Deployment Process](#Deployment-Process)
  - [Telehealth Module Deployment](#Telehealth-Module-Deployment)
  - [OpenEMR Deployment](#OpenEMR-Deployment)
- [Interoperability](#Interoperability)
- [Smart Guidelines module based on HAPI FHIR](#Smart-Guidelines-module-based-on-HAPI-FHIR)
- [Using the system](#Using-the-system)
  - [Patient finder](#Patient-finder)
  - [Add patient](#Add-patient)
  - [Professional agenda](#Professional-agenda)
  - [Patient appointment](#Patient-appointment)
  - [Adding clinical notes](#Adding-clinical-notes)
  - [Prescription](#Prescription)
  - [Farmacy](#Farmacy)
  - [Telehealth visit](#Telehealth-visit)
  - [Immunizations](#Immunizations)
  - [Smart Guidelines](#Smart-Guidelines)
  - [Patient Portal](#Patient-Portal)
- [References](#References)

## **Introduction**

**"All In One Telehealth Platform"** is a platform developed by the Pan American Health Organization (PAHO) with the aim of implementing a digital public good for Latin America and the Caribbean countries. It focuses on the electronic clinical record and telehealth modules, with the purpose of being an integrated information system that promotes equitable access to healthcare services.
The implementation of a digital public good such as this platform seeks to facilitate access to healthcare for people and communities who may otherwise face difficulties. The platform is composed of applications designed to be easily implemented and scaled, adapting to different countries and contexts, and being interoperable with common systems used in the health field. To achieve this, open source components are used that respond to the needs of countries and provide multiple benefits.

The "All In One Telehealth Platform" platform aims to improve care and patient follow-up, especially those with non-communicable diseases (NCDs). These diseases, such as cancer, cardiovascular diseases, diabetes, and chronic lung diseases, represent the leading cause of death and disability worldwide, being responsible for 71% of all deaths globally. In the Americas Region, around 5.5 million deaths related to NCDs are recorded.
Due to the chronic nature of these diseases, continuous care and adequate follow-up is needed. In this regard, the platform provides tools that help patients with this type of pathology to manage and control their disease effectively. In addition, it allows health professionals in remote areas to perform an "advanced triage" to assess and refer patients to an appropriate health center, thus avoiding unnecessary travel.

The "All In One Telehealth Platform" platform was developed in 2022 with the financial support of the United States Government and is currently in the testing phase in several countries in the region. Its implementation seeks to improve the quality of healthcare, promote equity in access to healthcare services, and provide more effective care to the people and communities of Latin America and the Caribbean.

## **Open Source Components. Definition and advantages**

Open source components are software whose source code is publicly available and can be freely modified, distributed and used. This type of development is characterized by being free, available to the general public, modifiable according to the specific needs of users and transparent by publishing its source code. Additionally, the open source approach promotes collaboration and knowledge sharing between developers and the user community, which leads to greater flexibility, innovation and continuous product improvement.
Open source solutions allow for greater customization and adaptability to the specific needs of each country. Developers can modify and adjust the source code to adapt the solutions to local requirements, which facilitates the implementation of healthcare systems that fit the particularities and specific requirements.
In addition, the open source approach encourages collaboration and contribution from the developer community. Experts from various fields can work together to improve and expand the functionality of the solutions, correct errors, and share best practices. This leads to continuous improvement of the solutions and to a higher quality of healthcare provided.
Another important benefit of using open source solutions is transparency and security. When the source codes are available, specialists can analyze them, identify vulnerabilities and perform security audits. This provides greater confidence in the integrity and security of the data and systems used in healthcare.

## **Chosen Solutions**

The **“All In One Telehealth Platform”** is based on OpenEMR and Jitsi Meet as open-source solutions.

* **OpenEMR** is widely used for electronic medical records, offering a comprehensive solution for managing medical records and scheduling appointments. Additionally, it allows customization according to the specific requirements of each country. 
* **Jitsi Meet** is relevant for telehealth, enabling online medical consultations, medical conferences, and remote collaboration among healthcare professionals. 
Both solutions are user-friendly, scalable, and secure for medical environments. The choice of these solutions is based on their integration, widespread adoption, and trust in their functionality and security. Implementing this platform with open-source components enhances flexibility, adaptability, transparency, and collaboration, improving healthcare and promoting equitable access to health services in America.

## **Privacy Policy**

The solution is based on two open-source solutions: OpenEMR for electronic medical records, and Jitsi Meet for telehealth platform.

**OpenEMR:** Is an open-source electronic medical record and medical practice management software. OpenEMR's privacy policy highlights its commitment to privacy protection and compliance with privacy regulations such as HIPAA. It focuses on the security of patient information and describes how data is managed within the system. It is licensed under CC 3.0 BY1 for a detailed evaluation of privacy and HIPAA compliance. https://www.open-emr.org/privacy/

**Jitsi (meet.jit.si):** Is an open-source video conferencing solution. The privacy policy of meet.jit.si, last updated on August 21, 2023, describes how 8x8, Inc., the primary contributor to the Jitsi.org video conferencing solution, processes personal information to provide the meet.jit.si service. This policy covers what personal information is processed and why, how this information is used, and how to contact the data protection officer of 8x8. It also ensures that they are not in the business of selling personal information to third parties and that they use the information to deliver and improve the meet.jit.si service. https://jitsimeet.es/privacy-policy#:~:text=El%20USUARIO%20debe%20tener%20presente,permanecer%C3%A1n%20en%20la%20red%20social.

## **Security and Encryption**
Regarding encryption and security points, each of the software includes the following features:

**OpenEMR** provides several security measures to protect patient data and comply with regulations such as HIPAA. https://www.open-emr.org/wiki/index.php/Securing_OpenEMR  Some of the security features include:
- Document encryption: OpenEMR uses the PHP mcrypt library for document encryption and decryption.
- Secure passwords: The use of strong and unique passwords is recommended, as well as password expiration.
- Multi-factor authentication: For an additional layer of security.
- Network and server configurations: It is suggested to open only port 443 (https) and consider a firewall that only allows traffic through this port.
- Apache hardening: It is recommended to allow only https and disable direct access to certain directories.

**Jitsi Meet** is a video conferencing solution that also focuses on the security and privacy of its users. https://jitsi.org/security/ The security features include:
- End-to-end encryption (E2EE): Jitsi Meet offers E2EE as an additional layer of security over the always-present transport encryption.
- Ephemeral rooms: Meeting rooms only exist while the meeting is active, meaning there is no connection to previous meetings that may have had the same name.
- Room name generator: To prevent unwanted access, randomly generated room names that are difficult to guess are used.
- Browser support: End-to-end encryption is available in certain browsers, but not all.

## Standards and Best Practices

OpenEMR and Jitsi utilize a variety of open standards and best practices to ensure their solutions are secure, reliable, and user-friendly.

**OpenEMR:**
- **Interoperability Standards**: OpenEMR supports Fast Healthcare Interoperability Resources (FHIR), which is a standard for the electronic exchange of health information.
- **ONC Certification**: OpenEMR 7.0.0 is certified by the Office of the National Coordinator for Health Information Technology (ONC), ensuring it meets the standards required for use in healthcare.
- **HIPAA Compliance**: OpenEMR adheres to the regulations of the Health Insurance Portability and Accountability Act (HIPAA) to protect the privacy and security of health information.
- **Open Source License**: OpenEMR is distributed under the GNU General Public License, allowing free use and modification.
- **Terminology** For diagnoses, the International Classification of Diseases (ICD-11) is used. The list of medications is organized according to the Anatomical Therapeutic Chemical (ATC) classification system. For medical procedures, the Systematized Nomenclature of Medicine Clinical Terms (SNOMED) is used.

**Jitsi:**
- **WebRTC Protocol**: Jitsi uses the WebRTC protocol to enable real-time communications such as video conferencing directly in the browser.
- **Apache License**: Jitsi is distributed under the terms of the Apache License, which means it is free and open-source software.
- **HIPAA Compliance**: Adheres to the regulations of the Health Insurance Portability and Accountability Act (HIPAA) to protect the privacy and security of health information. (https://community.jitsi.org/t/hipaa-compliance/14145/9)
- **Security Recommendations**: Jitsi promotes the use of strong passwords, access control, and keeping the software up-to-date to ensure secure meetings.
- **Performance Optimization**: Jitsi recommends avoiding adding other functionalities to the Jitsi Meet environment, as it can affect performance and complicate optimizations.


## **All In One Telehealth Platform technical choices**
The "All In One Telehealth Platform For The Americas" platform is based on OpenEMR and Jitsi Meet as open source solutions.
OpenEMR is a widely used electronic medical record (EMR) platform that provides a comprehensive solution for managing medical records, scheduling appointments and other clinical functions. OpenEMR allows customization and adaptation to the specific requirements of each country.
Jitsi Meet is a communication and video conferencing platform that is particularly relevant for telehealth, as it allows for online medical consultations, medical conferences and remote collaboration between healthcare professionals. Both solutions are easy to use, scalable and offer security options suitable for medical environments.
The choice of these open source solutions is based on their ability to integrate with the platform, their wide adoption, and the trust in their functionality, security, and scalability. The implementation of the "All In One Telehealth Platform For The Americas" platform with open source components strengthens its flexibility, adaptability, transparency, and collaboration contributing to improve healthcare and promoting equitable access to healthcare services.

## **Architecture**
All in One Platform have two independent modules:
* **Clinical Record Module** based on OpenEMR that allows the administration of user profiles, patient management, appointment management, clinical notes and other structured clinical forms, and problem management with CIE-11 coding.
* **Telehealth Module** based on Laravel and Jitsi that allows teleconsultations, file sharing between providers and patients, and registration of clinical notes. The data recorded in the virtual encounter can be shared with the Clinical Record Module or any other system through an API.
When a "telemedicine" type appointment is booked, the Clinical Record Module communicates with the Telehealth Module through a Laravel-based API, which records the virtual encounter data and generates a set of secret URLs for the admission of the provider and the patient.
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

# **Getting Started**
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
<img src="https://github.com/ciips-code/aiotp/assets/94637812/feebcae2-215b-442a-91c3-8c1f57b95085" width="75%" alt="Descripción de la imagen">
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
Edit this file with the following customizations: 
HTTP_PORT: Port that listens for http requests. Following the guide it will be 32080
HTTPS_PORT: Port that listens for https requests. It is not used in this deployment but by convention 32443 is configured
TZ: Time zone, it is configured in the same way as the frontend sub-module
PUBLIC_URL: URL of the backend sub-module. For this guide it will be https://vcbknd.portaldepacientes.com
JWT_APP_ID: Frontend integration identifier, must match the previously configured
JWT_APP_SECRET: Frontend integration secret key, must match the previously configured

Finally, you must run docker-compose up -d. Like the frontend, the first boot takes a few minutes

## **OpenEMR Deployment**
The first step is to clone the openemr-telesalud repository in your development environment. 
These commands clone the repository to a new directory named openemr and position itself inside it.

```
cd /opt/ops
git clone https://github.com/ciips-code/openemr-telesalud.git openemr
cd openmr
In the ciips/docker directory there are the necessary files for the deployment of the OpenEMR module, so it must be located in that directory
cdciips/docker
Copy the file .env.example to .env and docker-compose.prod.yml to docker-compose.yml
cp .env.example .env
cp docker-compose.prod.yml docker-compose.yml
```
.env file customizing the following parameters:
COMPOSE_PROJECT_NAME: Base name for the project within docker
MYSQL_ROOT_PASSWORD: Password for the root user in the MySQL container, use an extra strong password
MYSQL_PORT: Port where the MySQL container will listen, for security reasons this port must be protected from the outside. For this guide, port 30006 will be used.
MYSQL_DATABASE: Name of the database schema where the module data will be stored
MYSQL_USER: MySQL username that the module will use
MYSQL_PASSWORD: Password for the MySQL user of the module. Choose a strong password
TELEHEALTH_BASE_URL: base URL of the frontend sub-module of the telehealth module. For this guide, https://vc.portaldepacientes.com will be used
TELEHEALTH_PORT: Telehealth module listening port. For this guide 443 is used
TELEHEALTH_API_TOKEN: Token previously obtained after running docker-compose exec app php artisan token:issue in frontend sub-module
OPENEMR_PORT: Port where OpenEMR will listen for http requests. For this guide, port 30080 will be used.
Run the module with the command docker-compose up -d

## **Reverse proxy**
Nginx Proxy Manager (from now NPM) will be used as a reverse proxy solution in this document. 
In the case of using another solution, you need to consider that the backend of the telehealth module requires Websockets support, so this type of traffic must also be redirected.
NPM will be deployed to a directory called proxy in the home directory
```
cd /opt/ops
mkdir proxy
proxy cd
```
Within this directory, a docker-compose.yml file is created with the contents of the following link [https://pastebin.com/LbhRq22V ](https://pastebin.com/LbhRq22V)(due to the nature of YAML, it is impractical to copy the contents from this document). If you want to change the NPM web administration port, you can customize line 10, the default port is 81. If you want to customize, you must change the first number of the line. For example, if you want to use port 3081, edit the line like this: - '3081:81' .
You should run the command docker-compose up -d and wait.

## **Shared network between containers configuration**
For the communication between NPM and the modules, must be created a docker network and relevant containers connected to it. The first thing to do is create a new network, which will be called frontend. It is created with this command:
```
docker network create frontend
```
Subsequently, the containers that respond to HTTP requests must be connected and are the following:
* Proxy: nginx container
* openemr: openemr container
* Frontend teleconsultations: web container
* Backend teleconsultations: web container
The name of each container must be obtained with the docker ps command. 
The output of this command is a list of all active containers. In this case, the most important point is the NAMES column, where the names of the containers are listed. 
Each name is integrated with the directory name of the docker-compose.yml that originated it, followed by a hyphen, then the name of the service (openemr, nginx, web), followed by another hyphen and an instance number. 
Within this directory, a docker-compose.yml file is created with the contents of the following link http://pastebin.com/LbhRq22V (due to the nature of YAML, it is impractical to copy the contents of this document). If you want to change the NPM web administration port, you can customize line 10, the default port is 81. If you want to customize, you must change the first number of the line. For example, if you want to use port 3081, edit the line like this: -`3081:81´.
You should run the command docker-compose up -d and wait
For this guide, the containers are: (in red those that will be added to the frontend network)
* proxy-proxy-1
* jitsi-docker-jvb-1
* jitsi-docker-jicofo-1
* jitsi-docker-prosody-1
* jitsi-docker-web-1
* telehealth-web-1
* telehealth-app-1
* telehealth-database-1
* docker-openemr-1
* docker-mysql-1
To add each container to the network, use the docker network add frontend <container_name> command . 
In this case, the commands are the following:
```
docker network add frontend proxy-proxy-1
docker network add frontend jitsi-docker-web-1
docker network add frontend telehealth-web-1
docker network add frontend docker-openemr-1
```
## **NPM Configuration**
To configure NPM, you must open a browser and go to the IP or domain of the server and the chosen port.
For this guide, it is 81. Therefore the resultant URL is http://portaldepacientes.com:81/. 
The first phase is fundamental to avoiding certificate problems, so it used HTTP, not HTTPS. 
At the login, the default username and password must be entered:

* User : admin@example.com
* Password : change me

You have to choose a strong password when the system asks you to. 
After changing the data, you will enter the main NPM screen. Go to the Hosts menu, Proxy Hosts option to configure access to the modules.

On the next screen, the modules will be listed. Initially, this list will be empty. A new Host must be added by pressing the Add Proxy Host button. A popup will be open where you must configure the parameters for each service:

* Details tab
  - Domain names : the domain for the service is configured in this field, for example vc.portaldepacientes.com
  - Forward Hostname/IP: the container´s name must be specified in the same way that was added to the network in previous steps. The only exception is the proxy-proxy-1 container.
  - Forward Port: port to forward, always enter 80
  - Block common exploits : always enable
  - Websockets support : enable for jitsi-docker-web-1
* SSL tab
  - SSL Certificate: Select the "Request a new SSL certificate" option. Automatically, a Let's Encrypt certificate will be requested.  
  - Force SSL: Enable so that https is always used
  - HTTP/2 Support : Enable to enable better features
Then, save and wait a few seconds. Navigate to the new domain to verify that the configuration was correct.
Details of the three services that must be created and configured according to the values in this guide:
* OpenEMR
  - Details tab
    - Domain names :portaldepacientes.com www.portaldepacientes.com
    - Forward Hostname/IP : docker-openemr-1
    - Forward Port: 80
    - Block common exploits : Enable
  - SSL tab
    - SSL Certificate : Request a new SSL certificate
    - Force SSL: Enable
    - HTTP/2 Support : Enable
* frontend telehealth
  - Details tab
    - Domain names : vc.portaldepacientes.com
    - Forward Hostname/IP : telesalud-web-1
    - Forward Port: 80
    - Block common exploits : Enable
  - SSL tab
    - SSL Certificate : Request a new SSL certificate
    - Force SSL: Enable
    - HTTP/2 Support : Enable
* telehealth backend
  - Details tab
    - Domain names : vcbknd.portaldepacientes.com
    - Forward Hostname/IP : jitsi-docker-web-1
    - Forward Port: 80
    - Block common exploits : Enable
    - Websockets Support : Enable
  - SSL tab
    - SSL Certificate : Request a new SSL certificate
    - Force SSL: Enable
    - HTTP/2 Support : Enable
Following all these actions, the module's deployment is finished and ready to work. 
For the installation control, you must navigate to the URL defined for the OpenEMR module.
For this guide is [https://portaldepacientes.com ](https://portaldepacientes.com/).
You will see the login screen. The default login credentials are:
* Username : admin
* Password : AdminOps2023**
These credentials are standard for all docker installations. It is recommended to change them for protection.

# **Interoperability FHIR**

To improve efficiency and accuracy in managing healthcare data, we use the Fast Healthcare Interoperability Resources (FHIR) standard in several key use cases:

**Integrating external diagnostic study reports**
FHIR DocumentReference resources: We evaluate and manage external diagnostic study reports using FHIR DocumentReference resources. This requires the implementation of new POST and PUT operations to ensure that data is effectively and securely integrated into our systems.

**Vaccination record**
FHIR Immunization resource: To manage vaccination records, we use the FHIR Immunization resource. This allows for accurate and up-to-date tracking of vaccines administered to patients. Implementing new POST and PUT operations is essential to maintaining the integrity and currency of vaccination records.


**Medication dispensing**
FHIR MedicationRequest resource, “status” element: In managing medication dispensing, we use the FHIR MedicationRequest resource, paying particular attention to the “status” element. This requires the implementation of PUT and PATCH operations to update the status of medication requests efficiently and accurately.

All endpoint documentation is available in the [swagger](https://demo.portaldepacientes.com/swagger/index.html)


# **OpenEMR Custom FHIR Integration Module**

## Overview
The custom module for OpenEMR is designed to enable seamless integration with an external FHIR server, allowing for the transformation and synchronization of clinical records. This module focuses on converting OpenEMR data into FHIR-compliant resources and provides functionality to interact with FHIR's `$apply` operation on PlanDefinitions.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/e56f519f-68a2-4e85-b712-088fb9fefbf7" width="75%" alt="Arquitectura">
</p>

## Key Features

### 1. FHIR Connectivity
- The module establishes a connection with an external FHIR server using RESTful APIs. This allows OpenEMR to send and receive FHIR resources, ensuring interoperability with other systems that follow the FHIR R4 standard.

### 2. Data Transformation
- OpenEMR records such as patient demographics, clinical conditions, and procedures are transformed into corresponding FHIR resources. The primary resource mappings include:
    - **Patient**: Maps OpenEMR patient data to FHIR's `Patient` resource.
    - **Condition**: Maps clinical diagnoses and conditions from OpenEMR to the FHIR `Condition` resource.
    - **Procedure**: Converts OpenEMR procedures into the FHIR `Procedure` resource.
- The transformation is handled through a set of custom data mapping rules, ensuring compliance with the FHIR schema.

### 3. FHIR Resource Upload
- After transformation, the FHIR resources are automatically uploaded to the connected FHIR server.
- The module supports creating and updating resources on the FHIR server through HTTP `PUT` method.

### 4. `$apply` Operation
- The module is capable of executing the FHIR `$apply` operation, specifically targeting PlanDefinitions. Users can select a pre-configured set of PlanDefinitions from within the OpenEMR interface.
- The `$r5.apply` operation allows the system to execute clinical protocols, care plans, and workflows as defined by the PlanDefinition resources on the FHIR server. This operation ensures that clinical pathways and decision support workflows are applied based on predefined rules.

## Installation Instructions

To install and configure the OpenEMR Custom FHIR Integration Module, follow these steps:

1. **Clone the Repository**:
   Clone the module repository into the OpenEMR custom module directory:
   ```bash
   git clone https://github.com/ciips-code/openemr-cdss-smart.git /path/to/openemr/interface/modules/custom_modules/openemr-cdss-smart
    ```
2. **Login to OpenEMR**
    - Open your web browser and navigate to your OpenEMR instance.
    - Login with your credentials.

3. **Install and Enable the Module**
    - Once logged in, go to **Administration** > **Manage Modules**.
    - Locate the newly cloned module in the module list and click **Install**.
    - After installation, enable the module by selecting **Enable**.

4. **Configure Module Parameters**
    - Navigate to **Administration** > **Globals** > **Modules**.
    - Find the FHIR Integration module in the list and configure the following parameters:
        - FHIR server URL
        - Authentication credentials (OAuth 2.0, API keys, etc.)
        - Other configuration options such as resource mapping and PlanDefinition settings.

## **Using the system**
The following section contains all the information needed to use the "All-in-One Telehealth Platform for the Americas" effectively.
### **Login**
To log in to the "All In One Telehealth Platform For The Americas" platform, you must click on the provided link.
Enter your assigned username and password in the corresponding fields, and click on "Login".

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/0d0c8670-aa9b-4db6-b380-bf7dcc7b9f3e" width="50%" alt="Login">
</p>

### **Patient finder**
To search for a patient on the platform, follow these steps:
* Click on the "Patient Finder" option located at the top.
* Search for the patient using criteria such as their name, document type, and other relevant data.
* The system will display the results that match the search criteria.
* Select the desired patient from the list of results to access their data.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/10893d9a-a079-4e97-a7d0-68215dd93554" width="40%" alt="Patient fidnder">
</p>

### **Add patient**

To add a new patient to the "All-in-One Telehealth Platform for the Americas" platform, click on "+ Add New Patient". 
This option will allow you to add a new patient to the platform, where you can enter your personal information and relevant data in each of the sections:
* "Who" section: the patient's data must be completed, as mandatory fields, including Name, Surname, Birth name, Date of birth, Sex, type and document number

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/bd6dbda6-3be8-4df1-901a-a31f3618d260" width="50%" alt="Add Patient">
</p>

* "Contact" section: optionally you can fill in the contact information such as address, contact telephone numbers.

* “Options” section: additional information about the health provider can be completed. These fields are optional
* Once the data is completed, you must select "Create a new patient" and confirm its creation to finish with the patient's discharge.
* Once all the fields have been completed, click on "Save" to create the user. This will complete the registration process and the user will be registered on the platform with the specified data and access profile.

### **Professional`s agenda**

To register the professional's agenda once the professional has been created on the "All In One Telehealth Platform For The Americas" platform, the following steps must be follow-ed:
* On the top banner, click on the "Calendar" option.
* Click on the (+) sign, which will display a pop-up window, with provider and patient tabs.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/e35b70c4-2b14-4f37-b585-34aa9cefb206" width="50%" alt="Add Calendar">
</p>

* Select the “Provider” tab. In “Category”, select the corresponding option, for availability of consultations (in office), lunch hours, vacations, etc.
Select the start-end date, if applicable or select the days that apply, in Pref Cat , select the one that corresponds.
Once the form is completed, click on Save, and the schedules will show the availability of schedules to answer questions or block in case of vacations, etc.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a6b39f1b-fae7-4e9e-962e-72af96568168" width="50%" alt="Add Provider">
</p>

### **Patient appointment**

To make an appointment for a patient on the professional's agenda on the "All in One Telehealth Platform for the Americas" platform, the following steps must be followed:
* On the top banner, click on the "Calendar" option.
* Click on the (+) sign, which will display a pop-up window, with provider and patient tabs.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/1304cdc5-6978-4e37-a6ba-a692c1a9f90a" width="50%" alt="Add appointment">
</p>

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/178c7f70-8939-4961-855c-7aae6b09f754" width="50%" alt="Add Patinet appointments">
</p>

* Select the patient tab, you must first search for the patient for whom you want to generate the shift. When performing this action, a pop up will be generated where you can search by last name, ID.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/337361e3-16b4-496f-bdce-5c09b3ee49c6" width="50%" alt="Patient search">
</p>

* Once the patient has been selected, fill in the corresponding data and the start date of the appointment request.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/246ff826-2096-45c5-8d9a-0274ddeadb33" width="50%" alt="Appointment search">
</p>

* Click on “Find Available” where you will see the appointment offer for the professional and select the one you consider. You can select the start date to find appointment availability.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/9134ed8c-4d2e-482a-b6da-b79be3b9c18b" width="50%" alt="Available appointment">
</p>

* Once the appointment is selected, click on “Save” and the appointment given to the patient will be reserved in the professional's agenda.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ea3d1396-4b94-49ca-babc-7ada4bfdfb55" width="50%" alt="Scheduled appointment">
</p>

### **Adding clinical notes**

To record progress on the "All In One Telehealth Platform For The Americas" follow these steps:
* Access the patient's profile from the agenda by clicking on the name or through the patient search engine.
* Create a “New Encounter” or access an existing visit from the “Visit History”

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ead62116-3e47-4377-940e-c18f4258c055" width="50%" alt="MEdical Record dashboard">
</p>

* When creating a new visit, the system will inform you if there is already a scheduled visit and will provide an alert to record on it. If the record corresponds to the already scheduled visit, you must select "Cancel" to open it, otherwise you will click "Accept" to create a new one

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/5087b278-0a99-44e6-98d0-b64c2c481e28" width="50%" alt="Unavailable appointment slot">
</p>

Entering the appointment you can register in the different forms available as appropriate: Clinical Note, Medical Problem, SOAP, Vital Signs, Devices, Non-communicable Diseases.


<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/8b4c04ec-82fa-4a19-ae2a-0ffc67f875e7" width="50%" alt="Encounter register">
</p>

* Clinical Note: the following fields must be completed in this evolution record:
  * Date and Time: enter the date and time of the service.
  * Type of Clinical Note: "Physician Note" appears by default, it can be changed to "Nursing note"
  * Category: corresponding to the type of care, "Office Visit" appears by default, it can be modified to  "Second opinion" or “Telehealth Visit”
  * Narrative: free text field available to enter the record corresponding to the care
  * At the end of the registration, select "Save"
  * The Clinical Note is saved within the selected visit. If necessary, it is possible to modify the registration made.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/b111e333-4da9-4b77-94a8-737fa5dbd814" width="50%" alt="Clinical notes forms">
</p>

* **SOAP** – form available to record the evolution in a structured way in four sections:
  *_ Subjective:_ record what the patient reports
  * _Objective:_ record the findings obtained in the physical examination and the results of procedures and tests.
  * _Assessment:_ record the analysis carried out together with the confirmed, presumptive and/or ruled out diagnosis.
  * _Plan:_ record the behavior that will be taken with the patient
 At the end of the registration, select "Save". The SOAP form record is saved within the selected visit. If necessary, it is possible to modify the registration made.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a3dfade3-f10f-48c0-8e9c-fff6b603e5d4" width="50%" alt="SOAP Form">
</p>

* **Vitals** – within this form, the patient's vital signs can be recorded in a structured way, entering the values and their status according to the established normality ranges. Once saved, the record will remain within the selected visit. If necessary, it is possible to modify the form made.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/89ec25df-95d5-4248-8e99-3f64940ecb0e" width="50%" alt="Vitals forms">
</p>

* **Devices** – within this form you can record the result obtained in the devices used for the evaluation of the patient. Once saved, the record will remain within the selected visit. If necessary, it is possible to modify the form made.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/115d64b8-44e3-4d6d-9fac-e3f4f104c8ed" width="50%" alt="Devices forms">
</p>

* **Non-communicable Diseases (NCDs):** This is a form to record NCDs in a structured way. It consists of 4 sections. To access each one, the corresponding checkbox must be checked, consequently the content is expanded and the fields are enabled to complete (unchecking the checkbox compresses the information). The NCDs form record is saved within the selected visit. If necessary, it is possible to modify the registration made.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/d572c6b9-17c0-41eb-a98b-fd8df6009492" width="50%" alt="NCDs Form">
</p>

### **Prescription**

To issue a new prescription, simply click on “Prescriptions”.
<p align="center"> 
<img src="https://github.com/user-attachments/assets/347a3067-2da6-42fd-88c7-72d554596cd3" width="50%" alt="Add medication">
</p>

In this section, you will be able to view and manage all prescriptions associated with your patient profile. This includes the ability to edit existing prescriptions or add new ones as needed. To create a new prescription, first select the drug from the list. Then, fill in all required fields with the relevant information. Once this process is complete, click “Save” to finalize and issue the prescription.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/0176baaa-1086-4a14-82f4-47fdd3173583" width="50%" alt="Add medication">
</p>

To download or generate a PDF copy of your recipe, click the “Download PDF” button. If you prefer to print the recipe, you can choose to generate an HTML version by clicking “Generate for Print”


<p align="center"> 
<img src="https://github.com/user-attachments/assets/47d31777-2e28-4362-85ff-2c6419117b64" width="50%" alt="Add medication">
</p>


### **Farmacy**
**Access Pharmacy Stock** To access the pharmacy stock, select inventory and then “Management”. Once you click, you will see the list of registered medicines and their respective stocks.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/62fe00a7-fc43-4592-b3dd-6d6b9fc65abc" width="50%" alt="Farmacy Inventary">
</p>

The entire list of medications is displayed, and at the bottom, there is an option to add medications.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/8d4d5d4c-0441-4e0c-aad9-2bbc0d0e3307" width="60%" alt="Add drug">
</p>

**Add Medication**

To add a new medication to the system, you must complete all the information related to it, including the name of the drug among other details. Once you have filled out all the fields, click on “Add” to register the medication.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/97918d2c-5b9b-4475-a1f2-f6dae1adefde" width="50%" alt="Add medication">
</p>

**Adding Stock of Medications**

First, select the medication you want to add units to to increase the stock. When you click on it, a pop-up window will appear with the necessary fields to update the information. Fill in the required data and then click “Add” to confirm the addition of the stock to the system.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/24c11821-0545-4ab3-a701-1bea47608101" width="65%" alt="Add medication">
</p>

<p align="center"> 
<img src="https://github.com/user-attachments/assets/ef5b07a1-ecb9-44c4-9438-2b4233f6631d" width="50%" alt="Add medication">
</p>

## **Telehealth visit**

When scheduling a teleconsultation, an access link is generated. In the agenda it will be possible to view the status of the shift of the patients, changing to "@ arrived" in those patients who are waiting in the virtual waiting room.

* To access the Telehealth visit, you must select the link corresponding to "Professional"

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a96efb1f-df06-4aaf-abff-7eddc6702687" width="50%" alt="Telehealth visit">
</p>

* A new window will open where the telehealth visit will take place. To enter, you must select "Join meeting" and enable the microphone and camera for the platform.  After accessing, you must wait a few minutes for the patient to enter the teleconsultation.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/be307c1b-4b8f-400f-b2c4-97e9bf34476a" width="50%" alt="Telehealth visit. Professional login.">
</p>

* During the Telehealth visit, different functionalities are enabled that can be used:
  * Upload: This option allows you to share and send relevant files during the Telehealth visit, such as results of medical examinations, images or other documents necessary for the follow-up of the patient.
  * Clinical Note: in this section you can document the symptoms, diagnosis, recommendations and any other relevant information related to the telehealth visit.
  * Chat functionality: This functionality can be used in case of interruptions in the audio of the video call.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/dd23064a-967d-4018-abd6-1bf92cf95b30" width="50%" alt="Telehealth visit. Professional`s layout">
</p>

* File sharing functionality via attachments: in the right section of the screen you can see the files attached by the patient, they can be downloaded by clicking on the name.
* To attach and send a file to the patient, click "Upload File". A window will open in which you must select the file you want to send from the "Browse" functionality and then add a description to the chosen document.
* After adding the description and selecting the file, click "Upload". The patient will now be able to view the document in the list of files in the name of the professional. (In case of file selection error, you have to click "Cancel" and start over)

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/b9a5a618-f668-4fd5-82de-3632b4435901" width="50%" alt="File share">
</p>

* After adding the description and selecting the file, click "Upload". The patient will now be able to view the document in the list of files in the name of the professional. (In case of file selection error, you have to click "Cancel" and start over)
* At the bottom of the screen there are different buttons to activate and deactivate the camera and microphone, the Chat functionality and the button to end the telehealth visit.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a5a3c775-71cc-4977-a109-d29e9d6f9779" width="50%" alt="Telehealth consult options buttons">
</p>

* Chat functionality: Selecting the chat icon enables a window to exchange messages with the patient.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/9086ce9f-39de-4113-a2ce-3f2e3cda1593" width="50%" alt="Chat">
</p>

Once the telehealth visit is finished, you must select the button to end the video call. Finally, after completing the clinical note, click the "Finally Telehealth Visit" button.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a2dc0139-22ce-480c-9d66-bfd780f7b92c" width="50%" alt="Telehealth visit Ending">
</p>

When accessing the patient's Clinical Record, a Telehealth visit meeting will have been generated in which the records made on the Platform where the video call was made will have been migrated.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/cc0d6764-a134-48cd-aef4-5524c2afe75a" width="50%" alt="Visit History">
</p>

## **Immunizations**

To view the patient's immunizations, go to the overview. In this section, you will find the immunizations section, where you can see previous records and also add new records.

<p align="center">
<img src="https://github.com/user-attachments/assets/fe10c2d8-eba9-4ce5-b9f7-ece7e455d813" width="50%" alt="Immunizations">
</p>

To add a record, click on the immunization code where you will see all the vaccines to be able to record them in the Medical History. You can complete all the fields and finally save.

<p align="center">
<img src="https://github.com/user-attachments/assets/8f957bbb-3e6a-4879-8ee4-d2a3126087c9" width="50%" alt="Immunization Registration">
<img src="https://github.com/user-attachments/assets/6cf74b04-2201-4de2-87cc-f5e571fe722c" width="50%" alt="Immunizations">
</p>

In the documents section you can view the external records of immunizations associated with the patient.

<p align="center"> <img src="https://github.com/user-attachments/assets/b313a7c7-7838-4486-846c-362ef5d3b0b6" width="50%" alt="Immunizations"> </p>

## **Smart Guidelines**
Access the “Administrative” section and then “Global” to configure Smart Guidelines. Then, go to the “CDSS Custom Module”. Fill in the “PlanDefinition Identifiers (comma separated)” field and check the “Automatically mark pending procedure orders as in progress” option.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/167fef4d-94fc-4e54-95ca-87ae2b83e02f" width="50%" alt="cdss">
</p>

**CDSS System**

To access the Decision Support System, click on the CDS button. You will then see the plan selection; select the desired plan and then click “Run”. Here you will be able to view the recommendations associated with the patient based on their age, sex, and recorded problems.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/7096a7a7-a368-4d74-94b4-b5f141c4d961" width="50%" alt="smart CDSS">
<img src="https://github.com/user-attachments/assets/51e230be-2d3b-457c-8061-b83cc80355d6" width="50%" alt="Smart CDSS">
<img src="https://github.com/user-attachments/assets/1ad3f44d-9be4-4e7b-b8fb-5e951a38452d" width="50%" alt="Details screening">
</p>

## **Patient Portal**
To access the patient portal, you must enter the corresponding module. The user's email must be associated with the patient so that the user and password necessary for access are granted.

<p align="center">
<img src="https://github.com/user-attachments/assets/ca7faee2-2d33-42c6-b0fc-451399c00f5f" width="50%" alt="Access to the portal">
</p>

When you enter with the user and password, you will see the general panel. In the user name, you must click and select the patient panel option, where you will see the records of medications, problems, and allergies recorded in the patient's medical history.

<p align="center">
<img src="https://github.com/user-attachments/assets/35271129-4b0e-4694-9be5-f4eea91bd1c6" width="50%" alt="Dashboard">
<img src="https://github.com/user-attachments/assets/7d40624e-c325-4a49-a6b8-3b67a3a52112" width="50%" alt="Allergies">
</p>

**Displaying scheduled appointments**

To view scheduled appointments in the Medical History, click on appointments where you will see all the appointments scheduled for the patient with date/time and the link to access the teleconsultation.

<p align="center"> <img src="https://github.com/user-attachments/assets/35bbe767-eab1-49be-bedb-a7ef1b65207f" width="50%" alt="Citations"> <img src="https://github.com/user-attachments/assets/b438da3f-3d04-410c-b597-49 dbfe51476f" width="50%" alt="Schedule portal appointment"> </p>


## **References**

* [https://nginx.org/en/docs/](https://nginx.org/en/docs/)
* [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)
* [https://github.com/ciips-code/](https://github.com/ciips-code/)
* [https://github.com/ciips-code/ciips-telesalud/](https://github.com/ciips-code/ciips-telesalud/)
* [https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-quickstart/](https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-quickstart/)
* [https://laravel.com/docs/9.x](https://laravel.com/docs/9.x)
* [https://www.open-emr.org/wiki/index.php/OpenEMR_Wiki_Home_Page](https://www.open-emr.org/wiki/index.php/OpenEMR_Wiki_Home_Page)
* [https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm)