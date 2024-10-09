## **Tabla de contenidos:**
- [Introducción](#Introducción)
- [Beneficios de código abierto](#Beneficios-de-código-abierto)
  - [Soluciones Elegidas](#Soluciones-Elegidas)
- [Políticas de privacidad](#Politicas-de-privacidad)
- [Seguridad y cifrado](#Seguridad-y-cifrado)
- [Estándares y mejores prácticas](#Estándares-y-mejores-prácticas)
- [Arquitectura](#Arquitectura)
- [Caracteristicas Técnicas](#Caracteristicas-Técnicas)
   - [Requisitos de Instalación](#Requisitos-de-Instalación)
- [Manual de Despliegue](#Manual-de-Despliegue)
  - [Instalación de MySQL](#Instalación-de-MySQL)
  - [Instalación de NGINX + PHP-FPM + Composer](#Instalación-de-NGINX-+-PHP-FPM-+-Composer)
- [Despliegue de Módulo de Telesalud](#Despliegue-de-Módulo-de-Telesalud)
  - [Submódulo frontend](#Submódulo-frontend)
  - [Submódulo backend](#Submódulo-backend)
- [Despliegue de OpenEMR](#Despliegue-de-OpenEMR)
- [Interoperabilidad FHIR](#Interoperabilidad-FHIR)
- [Módulo de integración FHIR personalizado de OpenEMR](#Módulo-de-integración-FHIR-personalizado-de-OpenEMR)
- [Manual de Usuario](#Manual-de-Usuario)
  - [Buscador de pacientes](#Buscador-de-pacientes)
  - [Alta de pacientes](#Alta-de-pacientes)
  - [Alta de Usuario](#Alta-de-Usuario)
  - [Alta de Agenda del profesional](#Alta-de-Agenda-del-profesional)
  - [Agenda de Turno para paciente](#Agenda-de-Turno-para-paciente)
  - [Registro de evolución](#Registro-de-evolución)
  - [Prescripciones](#Prescripciones)
  - [Ordenes](#Ordenes)
  - [Farmacia](#Farmacia)
  - [Teleconsulta](#Teleconsulta)
  - [Inmunizaciones](#Inmunizaciones)
  - [Smart Guidelines](#Smart-Guidelines)
  - [Portal de Pacientes](#Portal-de-Pacientes)
- [Documentación de Referencia](#Documentación-de-Referencia)

## **Introducción**
&quot;**All In One Telehealth Platform**&quot; es una plataforma desarrollada por la Organización Panamericana de la Salud (OPS) para implementar un bien público digital en América Latina y el Caribe. Se enfoca en registro clínico electrónico y telesalud, con el objetivo de facilitar el acceso a la atención médica. La plataforma utiliza código abierto y busca mejorar la atención y seguimiento de pacientes con enfermedades no transmisibles. Además, permite a profesionales de salud en áreas remotas realizar evaluaciones avanzadas y derivar pacientes a centros adecuados. Financiada por el Gobierno de los Estados Unidos, está en fase de prueba en varios países de la región.
Su implementación busca mejorar la calidad de la atención médica, promover la equidad en el acceso a los servicios de salud y brindar una atención más efectiva a las personas y comunidades de América Latina y el Caribe.

## **Beneficios de código abierto**
Los componentes de código abierto son programas cuyo código fuente está disponible públicamente y puede ser modificado, distribuido y utilizado libremente. Este enfoque fomenta la colaboración, la personalización y la mejora continua del software. En el ámbito de la salud, las soluciones de código abierto permiten adaptar sistemas a las necesidades específicas de cada país y mejorar la calidad de la atención médica. Además, la transparencia y seguridad se logran al permitir que los especialistas analicen y auditen los códigos fuente.

## **Soluciones Elegidas**
La plataforma **“All In One Telehealth Platform”** se basa en OpenEMR y Jitsi Meet como soluciones de código abierto.

* **OpenEMR** es ampliamente utilizado para el registro clínico electrónico, ofreciendo una solución integral para la gestión de registros médicos y programación de citas. Además, permite la personalización según los requisitos específicos de cada país.
* **Jitsi Meet** es relevante para la telesalud, permitiendo consultas médicas en línea, conferencias médicas y colaboración remota entre profesionales de la salud. Ambas soluciones son fáciles de usar, escalables y seguras para entornos médicos.

La elección de estas soluciones se basa en su integración, amplia adopción y confianza en su funcionalidad y seguridad. La implementación de esta plataforma con componentes de código abierto fortalece la flexibilidad, adaptabilidad, transparencia y colaboración, mejorando la atención médica y promoviendo el acceso equitativo a los servicios de salud en América.

## **Política de Privacidad:**
La solución esta basada en 2 soluciones de opensource OpenEMR para el registro médico electrónico, y Jitsi Meet para la videoconsultas.

**OpenEMR:** Es un software de registro médico electrónico y gestión de práctica médica de código abierto. La política de privacidad de OpenEMR destaca su compromiso con la protección de la privacidad y el cumplimiento de las regulaciones de privacidad como la HIPAA. Se enfoca en la seguridad de la información del paciente y describe cómo se manejan los datos dentro del sistema. Cuenta con licencias por CC 3.0 BY1. Para una evaluación detallada de la privacidad y el cumplimiento con la HIPAA.

**Jitsi (meet.jit.si)** Es una solución de videoconferencia de código abierto. La política de privacidad de meet.jit.si, actualizada por última vez el 21 de agosto de 2023, describe cómo 8x8, Inc., el principal contribuyente a la solución de videoconferencia de Jitsi.org, procesa la información personal para proporcionar el servicio de meet.jit.si. Esta política cubre qué información personal se procesa y por qué, cómo se utiliza esta información y cómo contactar al oficial de protección de datos de 8x8. Además, se asegura de que no están en el negocio de vender información personal a terceros y que utilizan la información para entregar y mejorar el servicio de meet.jit.si.

## **Seguridad y cifrado**

Con respecto a los puntos de cifrado y seguridad cada uno de los software incluyen las siguientes características:

**OpenEMR** proporciona varias medidas de seguridad para proteger los datos de los pacientes y cumplir con las regulaciones como la HIPAA. Algunas de las características de seguridad incluyen:
- Cifrado de documentos: OpenEMR utiliza la biblioteca PHP mcrypt para el cifrado y descifrado de documento.
- Contraseñas seguras: Se recomienda el uso de contraseñas fuertes y únicas, así como la expiración de contraseñas.
- Autenticación multifactor: Para una capa adicional de seguridad.
- Configuraciones de red y servidor: Se sugiere abrir solo el puerto 443 (https) y considerar un firewall que solo permita tráfico a través de este puerto.
- Hardening de Apache: Se recomienda solo permitir https y desactivar el acceso directo a ciertos directorios.

**Jitsi Meet** es una solución de videoconferencia que también se enfoca en la seguridad y privacidad de sus usuarios. Las características de seguridad incluyen:
- Cifrado de extremo a extremo (E2EE): Jitsi Meet ofrece E2EE como una capa adicional de seguridad sobre el cifrado de transporte siempre presente3.
- Salas efímeras: Las salas de reuniones solo existen mientras la reunión está activa, lo que significa que no hay conexión con reuniones anteriores que puedan haber tenido el mismo nombre.
- Generador de nombres de sala: Para evitar accesos no deseados, se usan nombres de sala generados aleatoriamente que son difíciles de adivinar.
- Soporte de navegador: El cifrado de extremo a extremo está disponible en ciertos navegadores, pero no en todos.

## **Estándares y mejores prácticas**

OpenEMR y Jitsi utilizan una variedad de estándares abiertos y mejores prácticas para asegurar que sus soluciones sean seguras, confiables y fáciles de usar;

**OpenEMR:**
- Estándares de Interoperabilidad: OpenEMR soporta Fast Healthcare Interoperability Resources (FHIR), que es un estándar para el intercambio electrónico de información de salud1.
- Certificación ONC: OpenEMR 7.0.0 está certificado por la Oficina Nacional de Coordinación de Tecnología de la Información en Salud (ONC), lo que garantiza que cumple con los estándares requeridos para el uso en el cuidado de la salud1.
- Cumplimiento de HIPAA: OpenEMR se adhiere a las regulaciones de la Ley de Portabilidad y Responsabilidad de Seguros de Salud (HIPAA) para proteger la privacidad y seguridad de la información de salud1.
- Licencia de Código Abierto: OpenEMR se distribuye bajo la Licencia Pública General de GNU, lo que permite su uso y modificación libremente.
- Terminologia: Para diagnósticos, se emplea la Clasificación Internacional de Enfermedades (CIE-11). El listado de medicamentos se organiza según el sistema de Clasificación Anatómica, Terapéutica y Química (ATC). En el caso de procedimientos médicos, se utiliza el Sistema de Nomenclatura de Medicina Clínica (SNOMED).

**Jitsi:**
- Protocolo WebRTC: Jitsi utiliza el protocolo WebRTC para permitir comunicaciones en tiempo real como videoconferencias directamente en el navegador3.
- Licencia Apache: Jitsi se distribuye bajo los términos de la licencia Apache, lo que significa que es software libre y de código abierto.
- Recomendaciones de Seguridad: Jitsi promueve el uso de contraseñas fuertes, control de acceso y mantener el software actualizado para asegurar reuniones seguras.
- Optimización del Rendimiento: Jitsi recomienda evitar agregar otras funciones al entorno de Jitsi Meet, ya que puede afectar el rendimiento y complicar las optimizaciones.
Estas son solo algunas de las prácticas y estándares que utilizan OpenEMR y Jitsi para mantener la calidad y seguridad de sus servicios. Si necesitas más información o tienes otras preguntas, estaré aquí para ayudarte.

## **Arquitectura**
La plataforma All in One está compuesta por dos módulos independientes:

* Módulo de registro clínico basado en OpenEMR que permite la administración de perfiles de usuarios, gestión de alta de pacientes, administración de agendas y turnos, registro clínico con notas clínicas y otros formularios de carga estructurada y gestión de problemas con codificación CIE 11.
* Módulo de Telesalud basado en Laravel y Jitsi que permite realizar Teleconsultas, compartir archivos entre los profesionales y los pacientes, así como realizar notas médicas. Los datos registrados en las teleconsultas pueden ser luego compartidos con el otro módulo o cualquier otro sistema de registros clínicos a través de una API.

Cuando se reserva un turno de tipo de consulta “telemedicina”, el módulo del registro clínico se comunica con el módulo de telemedicina a través de una API basada en Laravel, que registra los datos de la teleconsulta y genera un set de URLs secretas para el ingreso del profesional y el paciente.
Laravel ofrece seguridad al módulo evitando que usuarios malintencionados puedan conectarse en una teleconsulta, además limita los tiempos de uso del servicio de Jitsi para evitar un uso indiscriminado de la plataforma. Cuando suceden ciertos eventos, como la conexión del profesional, del paciente, o el fin de la teleconsulta; se informa al módulo de historia clínica a través de notificaciones vía http. Al momento en el que el módulo de historia clínica recibe la notificación del fin de la teleconsulta, recupera los datos de la misma y las integra al resto de las notas clínicas. Los datos a recuperar son los tiempos de conexión, notas médicas, chat y archivos compartidos.

## **Caracteristicas Técnicas**
Se requiera las siguientes características:
* Software 100% código abierto.
* Software compatible con PHP 8.1 y superior.
* Plataforma de historia clínica basada en OpenEMR 7.0.
* Plataforma de telesalud basada en Laravel 9.19 y Jitsi stable-7648-4.
* Módulos independientes compatibles con docker-compose para un despliegue rápido y sencillo.

## **Requisitos de Instalación**
Se requiere al menos un servidor de 2 núcleos o VPS de 4 núcleos con 2 GB de RAM y 10 GB de espacio en disco.
Los requisitos varían de acuerdo a la cantidad de usuarios concurrentes requerida y las condiciones del servicio del proveedor.
Si se utiliza un solo servidor es recomendable el uso de docker con el fin de aislar los módulos. También se recomienda contar con un dominio administrable con el fin de poder asignar un subdominio a cada componente del software.

## **Manual de Despliegue**

### **Requerimientos Minimos**
Los requerimientos variarán de acuerdo a la cantidad esperada de usuarios, lo más importante a tener en cuenta es la cantidad de teleconsultas simultáneas esperadas. Si bien Jitsi hace el mayor esfuerzo posible en mantener una conexión P2P en videoconferencias, se espera que en algunos casos esto no sea posible, por lo que se debe estimar cierta capacidad de red por cada llamada. Esto variará de acuerdo a las condiciones de los usuarios. En resumen, los requerimientos mínimos son los siguientes.
Un servidor o VPS con 2 o 4 núcleos dedicados, al menos 2 GB de RAM (como se mencionó anteriormente, esto variará de acuerdo al uso que se le dé)
Un dominio con 3 subdominios cuyos registros DNS A apuntan a la IP del servidor,
Certificados SSL para los tres subdominios.
Conocimientos intermedios o avanzados de Linux.

### **Proceso de Despliegue**

En esta guía se toma como escenario un servidor con una instalación limpia de Ubuntu 22.04. Se cuenta con un usuario con permisos de sudo. La guía solamente aborda la seguridad de los módulos a desplegar, la seguridad del servidor es responsabilidad del administrador y excede el enfoque de esta guía. Los únicos puertos que requieren estar abiertos a internet son los siguientes:
* TCP
  - 80 (http)
  - 443 (https)
* UDP
  - 10000 (Jitsi videobridge, en caso de instalar módulo de telesalud)
Esta guía describe los comandos necesarios para una instalación estándar de los módulos en el ambiente descrito anteriormente. Los comandos pueden variar si el entorno no es el mismo o existen otros requerimientos para el despliegue, por lo que es deseable que se posean conocimientos en Linux y las tecnologías utilizadas. Los módulos de OpenEMR y telesalud son independientes, por lo que es posible omitir el despliegue de uno de ellos si no se lo va a utilizar.
Debido a que múltiples servicios requieren de los puertos http y https se utiliza un reverse proxy basado en Nginx que enruta el tráfico en base al dominio solicitado y PHP-FPM que ejecuta los scripts PHP en caso de ser necesario. El siguiente diagrama muestra gráficamente la estructura de la solución desplegada: Figura 1.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/d2ded692-55ee-4614-ad68-bbe2ec240144" width="75%" alt="Descripción de la imagen">
</p>
Figura 1. Diagrama All in one

En primer lugar, se instalarán MySQL (se puede optar por MaríaDB si se desea), Nginx, PHP-FPM y Composer debido a que estás son dependencias de ambos módulos. Luego se procede al despliegue de los módulos. Ambos módulos son independientes entre sí, por lo que se puede omitir el despliegue de uno u otro en caso de no ser necesarios.

#### **Instalación de MySQL**
Primero se instalará el servidor de MySQL y se configurará una contraseña para root con los siguientes comandos. Debe utilizar una contraseña fuerte para el usuario root:
```
sudo apt install mysql-server
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ‘password
para root’';
exit;
```
Luego se ejecuta el siguiente comando para asegurar la instalación de MySQL.
```
sudo mysql_secure_installation
```
El comando solicita al usuario una serie de parámetros de configuración:
* Se solicita una contraseña para root. Se debe ingresar una contraseña fuerte
* Se pregunta si se desea activar la validación de passwords, esto fuerza a los usuarios a utilizar passwords de cierto nivel mínimo de seguridad. Si se elige que sí, a continuación se solicitará el nivel mínimo de seguridad a utilizar
* Se pregunta si se desea eliminar usuarios anónimos, se debe responder sí (y)
* Se pregunta si se desea restringir el acceso remoto del usuario root. Es recomendable elegir sí
* Se pregunta si se desea eliminar la base de datos de prueba. Es recomendable elegir sí
* Se pregunta si se desean actualizar los datos de acceso en memoria. Elegir sí.
Luego de estos pasos MySQL está listo para funcionar, se puede probar conectar al servidor con el comando mysql -u root -p, el cuál solicitará la contraseña de root. Debería conectarse de manera exitosa.

#### **Instalación de NGINX + PHP-FPM + Composer**
A continuación se instalará Nginx, que actuará de Reverse Proxy, PHP que ejecutará los scripts PHP de los módulos y Composer que gestionará las dependencias de los módulos.
Primero, se instala Nginx con el siguiente comando: sudo apt install nginx
Con esto, debe quedar instalado el servidor web, se puede probar navegar hacia la ip del servidor y se debe visualizar una página de bienvenida.
Luego se instalará PHP-FPM con las extensiones necesarias para los módulos, para ello se agrega el repositorio de ondrej/php, el cual contiene todos los paquetes necesarios y los mantiene a través del tiempo. Se deben ejecutar los siguientes comandos:
```
sudo apt install software-properties-common ca-certificates lsb-release apt-transport-https -y LC_ALL=C.UTF-8 sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php8.1-fpm php8.1-mysql php8.1-bcmath php8.1-xml php8.1-zip php8.1-curl php8.1-mbstring php8.1-gd php8.1-tidy php8.1-intl php8.1-cli php8.1-soap imagemagick libtiff-tools php8.1-ldap php8.1-ctype
```
Para que PHP funcione correctamente con los módulos, se deben modificar algunos parámetros de configuración de PHP en el archivo 
```
/etc/php/8.1/fpm/php.ini.
``` 
A continuación se detallan los parámetros a modificar:
* memory_limit: 512M, es el límite de memoria RAM a utilizar por cada script
* post_max_size: 30M, es el tamaño máximo del cuerpo de una petición, esto sirve
* para que los usuarios puedan subir archivos más grandes al servidor. Puede ajustar este parámetro a sus necesidades
* max_input_vars: 3000, es la cantidad máxima de variables que puede ingresar un usuario en un formulario
* mysqli.allow_local_infile: On, necesario para un correcto funcionamiento del cliente MySQL
Luego se debe reiniciar el servicio de php. También es deseable agregar el o los usuarios que administrarán el servidor al grupo www-data para evitar problemas de permisos. Este proceso se puede automatizar con los siguientes comandos:
```
sudo sed -i 's/memory_limit = 128M/memory_limit = 512M/' /etc/php/8.1/fpm/php.ini
sudo sed -i 's/post_max_size = 8M/post_max_size = 30M/' /etc/php/8.1/fpm/php.ini
sudo sed -i 's/upload_max_filesize = 2M/upload_max_filesize = 30M/' /etc/php/8.1/fpm/php.ini
sudo sed -i 's/;max_input_vars = 1000/max_input_vars = 3000/g' /etc/php/8.1/fpm/php.ini
sudo sed -i 's/;mysqli.allow_local_infile = On/mysqli.allow_local_infile = On/g' /etc/php/8.1/fpm/php.ini
sudo systemctl restart php8.1-fpm
sudo usermod -a -G www-data <usuario>
```
Por último se debe instalar Composer con los siguientes comandos:
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```
### **Despliegue de Módulo de Telesalud**
El módulo de Telesalud se compone de dos submódulos. Un submódulo de backend basado en Jitsi, que provee el servicio de videoconferencia; el segundo submódulo es el de frontend basado en Laravel, que provee seguridad, control y características extras al módulo de telesalud.

#### **Submódulo frontend**
Primero, se crea un esquema de base de datos, un usuario y se le asignan permisos al usuario para usar el esquema. Por simplicidad, en esta guía se utiliza ‘telesalud’ como nombre de esquema y usuario, y ‘abc123’ como contraseña. Se recomienda utilizar una contraseña fuerte en el despliegue de producción.
```
mysql -u root -p
CREATE DATABASE telesalud;
CREATE USER 'telesalud'@'localhost' IDENTIFIED BY ‘abc123’;
GRANT ALL PRIVILEGES ON telesalud.* TO ‘telesalud’@’localhost’;
FLUSH PRIVILEGES;
exit;
```
> **Nota:** la palabra localhost significa que el usuario solo puede conectarse desde el mismo equipo, si lo desea puede cambiarlo por una IP de la que desea conectarse o ‘%’ si desea poder conectarse desde cualquier ubicación remota. Se recomienda permitir sólo conexiones locales y utilizar un túnel SSH si se desea conectar remotamente.
El siguiente paso consiste en descargar los archivos del submódulo frontend del repositorio.
En esta guía se define que la ubicación de los archivos será en un nuevo directorio en /opt llamado ‘ops’. Los siguientes comandos crean el directorio ‘ops’ y dentro un nuevo directorio ‘telesalud’ que alojará los archivos del módulo, luego se realiza una operación pull de git sobre el repositorio del módulo de telesalud y se ingresa al directorio:
```
cd /opt
sudo mkdir ops
sudo chown -R <usuario>:<usuario> ops
cd ops
git clone https://github.com/ciips-code/ciips-telesalud.git telesalud
cd telesalud`
```
Se debe hacer una copia del archivo .env.example llamada .env y editarlo con un editor de texto:
```
cp .env.example .env`
nano .env`
```
Dentro de este archivo se encuentran comentadas las líneas que se deben personalizar, se las detalla además a continuación las necesarias para este despliegue.

* **APP_URL:** Url principal del módulo, en esta guía se utilizará el dominio portaldepacientes.com como dominio principal, y este submódulo utilizará el subdominio vc. De manera que el valor del campo en esta guía ser https://vc.portaldepacientes.com/
* **LANGUAGE:** Idioma del módulo, los valores aceptados son es y en.
* **TIMEZONE:** Zona horaria, se pueden consultar los valores posibles en https://www.php.net/manual/en/timezones.php
* **NOTIFICATION_URL:** Una URL para el endpoint de OpenEMR que recibirá las notificaciones sobre cambios en teleconsultas. Para esta guía será https://openemr.portaldepacientes.com/telehealth/controllers/C_TSalud_Vc.php?action=notify
* **NOTIFICATION_TOKEN:** En caso de que el endpoint requiera seguridad, se establece el token
* **8DB_HOST:** En esta guía la base de datos y el módulo se encuentran en el mismo equipo, por lo tanto se debe ingresar ‘localhost’
* **DB_DATABASE:** Nombre del esquema de base de datos, de acuerdo al nombre ingresado previamente, se debe ingresar ‘telesalud’
* **DB_USERNAME:** Nombre de usuario de base de datos que utilizará el submódulo, de acuerdo al nombre ingresado previamente, se debe ingresar ‘telesalud’
* **DB_PASSWORD:** Contraseña de base de datos, de acuerdo a la contraseña ingresada previamente, se debe ingresar ‘abc123’
* **JITSI_PROVIDER:** El submódulo de frontend tiene la posibilidad de trabajar con el submódulo de backend hosteado localmente o bien con la instancia pública de Jitsi, por cuestiones de seguridad esta última opción no es recomendada. Los valores posibles son jitsi para utilizar la instancia pública o self para utilizar una instancia hosteada por usted.
* **JITSI_BASE_URL:** URL base del submódulo de backend, para esta guía se utilizará https://vcbknd.portaldepacientes.com/
* **JITSI_APP_ID: Identificador de la integración con Jitsi, debe coincidir con el valor configurado en Application id de Jitsi. Para esta guía se utilizará ‘telesalud’
* **JITSI_APP_SECRET:** Token secreto de la integración con Jitsi, debe coincidir con el valor configurado en Application secret en la configuración de Jitsi. Para esta guía se utilizará OafDjrVt8r pero es recomendable utilizar una clave fuerte

Luego se debe guardar y salir. A continuación se instalarán las dependencias del submódulo con Composer, luego se creará una clave única y se inicializará el esquema de base de datos. Se deben ingresar los siguientes comandos:
```
composer install
php artisan key:generate
php artisan migrate
```
Con el siguiente comando se genera un token pa ra utilizar la API del módulo, se debe guardar este token par su posterior utilización php artisan token:issue
El submódulo cuenta con directorios que deben ser escribibles por el usuario que ejecuta PHP-FPM y Nginx, por defecto es www-data. Con el siguiente comando se cambian los permisos de los directorios necesarios:
```
sudo chown -R www-data:www-data bootstrap/cache storage/logs storage/framework storage/app
```
Por último, se debe configurar Nginx para utilizar el submódulo, para ello cree un nuevo archivo en `/etc/nginx/sites-enabled` llamado ‘telesalud.conf’. Se debe insertar el contenido de este gist en github, modificando los parámetros que sean necesarios, los cuales están comentados en el gist. Se deben modificar obligatoriamente los siguientes datos:
* server_name: dominio que apunta al submódulo, para esta guía se ingresa ‘vc.portaldepacientes.com’. NOTA: este parámetro se encuentra dos veces en el archivo, se debe modificar ambos
* root: path que apunta a la carpeta public del submódulo. Para esta guía se ingresa  ‘/opt/ops/telesalud/public’
* ssl_certificate: ubicación del archivo de certificado, previamente copiado al servidor. Para esta guía se utiliza ‘/etc/ssl/private/vc.crt’
* ssl_certificate_key: ubicación del archivo de clave del certificado, previamente copiado al servidor. Para esta guía se utiliza `‘/etc/ssl/private/vc.key’`
Para editar el archivo ingrese el siguiente comando
sudo nano /etc/nginx/sites-enabled/telesalud.conf
Por último, se debe comprobar que la configuración de Nginx sea correcta con el comando sudo nginx -t. Si la salida del comando indica que está correcto, se debe reiniciar el servicio de Nginx con el siguiente comando.
```
sudo /etc/init.d/nginx reload
```
#### **Submódulo backend**
Antes de desplegar el submódulo, se debe agregar una dependencia y habilitar el repositorio universe en el sistema:
```
sudo apt install gnupg2
sudo apt-add-repository universe
sudo apt update
```
Debido a que Jitsi tiene su propio repositorio, se debe agregar las claves para utilizarlo, luego agregar el repositorio y además instalar lua5.2 que es una dependencia necesaria. Se debe ingresar los siguientes comandos:
```
sudo curl -sL https://prosody.im/files/prosody-debian-packages.key -o
/etc/apt/keyrings/prosody-debian-packages.key
echo "deb [signed-by=/etc/apt/keyrings/prosody-debian-packages.key]
http://packages.prosody.im/debian $(lsb_release -sc) main" | sudo tee
/etc/apt/sources.list.d/prosody-debian-packages.list
sudo apt install lua5.2
curl https://download.jitsi.org/jitsi-key.gpg.key | sudo sh -c 'gpg --dearmor >
/usr/share/keyrings/jitsi-keyring.gpg'
echo 'deb [signed-by=/usr/share/keyrings/jitsi-keyring.gpg] https://download.jitsi.org stable/' |
sudo tee /etc/apt/sources.list.d/jitsi-stable.list > /dev/null
sudo apt update
```
El siguiente comando descarga e instala Jitsi
```
sudo apt install jitsi-meet
```
Esto iniciará un asistente de instalación que solicitará una serie de datos a configurar:
* Dominio a utilizar: se debe ingresar el subdominio asignado para el backend, para esta guía será vcbknd.portaldepacientes.com
* Certificado a utilizar: ingresar una de las 3 opciones
  - Let’s encrypt certificates: utilizar certificados obtenidos automáticamente de Let’s encrypt. Esta opción es recomendada solo si no se tiene un certificado para el subdominio.
     - Al seleccionar esta opción se solicitará un email de contacto para registrar en Let’s encrypt
  - I want to use my own certificate: utilizar certificados previamente obtenidos. Opción recomendada, pero se deben obtener previamente certificados pagos y copiarlos al servidor
    - Al seleccionar esta opción se solicitará la ruta del archivo de certificado y clave
  - Generate a new self-signed certificate: generar certificado auto-firmado. Esta opción solo es viable para ambientes de desarrollo.

El instalador de Jitsi modifica la configuración de Nginx, por lo que es necesario comprobar que haya quedado correcta con el comando sudo nginx -t. Si la salida del comando indica que está correcto, se debe reiniciar el servicio de Nginx con el siguiente comando:
```
sudo /etc/init.d/nginx reload
```
Luego se debe instalar jitsi-meet-tokens. Este plugin de Jitsi restringe el acceso a la plataforma a usuarios que posean un token JWT válido para evitar el uso indebido del servicio. Se debe ingresar el siguiente comando.
```
sudo apt install jitsi-meet-tokens
```
Esto iniciará un asistente que solicitará datos a configurar:
* Application id: Debe coincidir con el valor configurado en el parámetro JITSI_APP_ID del archivo .env del frontend
* Application secret: Debe coincidir con el valor configurado en el parámetro JITSI_APP_SECRET del archivo .env del frontend

Opcionalmente se puede cambiar el logo de la marca de agua que aparece en la pantalla de Jitsi, el siguiente comando reemplaza la marca de agua original con el logo de la OPS:
```
sudo cp /opt/ops/telesalud/jitsi-docker/resources/watermark.png
/usr/share/jitsi-meet/images/watermark.svg
```
Luego de estos pasos ya se encuentra levantado el módulo de telesalud. Puede comprobarlo utilizando Postman con los ejemplos:
(https://documenter.getpostman.com/view/2176254/2s847HPYG1).

### **Despliegue de OpenEMR**
Primero, se crea un esquema de base de datos, un usuario y se le asignan permisos al usuario para usar el esquema. Por simplicidad, en esta guía se utiliza ‘openemr’ como nombre de esquema y usuario, y ‘abc123’ como contraseña. Se recomienda utilizar una contraseña fuerte en el despliegue de producción.
```
mysql -u root -p
CREATE DATABASE openemr;
CREATE USER 'openemr'@'localhost' IDENTIFIED BY ‘abc123’;
GRANT ALL PRIVILEGES ON openemr.* TO ‘openemr’@’localhost’;
FLUSH PR`IVILEGES;
exit;
```
> **Nota:** La palabra localhost significa que el usuario solo puede conectarse desde el mismo equipo, si lo desea puede cambiarlo por una IP de la que desea conectarse o ‘%’ si desea poder conectarse desde cualquier ubicación remota. Se recomienda permitir sólo conexiones locales y utilizar un túnel SSH si se desea conectar remotamente.

El siguiente paso consiste en descargar los archivos del módulo OpenEMR del repositorio.
Al igual que con el módulo de telesalud, se define que la ubicación de los archivos será en un nuevo directorio en /opt llamado ‘ops’. Los siguientes comandos crean el directorio ‘ops’ (omitir este paso si ya se desplegó el módulo de telesalud) y dentro un nuevo directorio ‘openemr’ que alojará los archivos del módulo, luego se realiza una operación pull de git sobre el repositorio del módulo de OpenEMR y se ingresa al directorio:
```
cd /opt
sudo mkdir ops
sudo chown -R <usuario>:<usuario> ops
git clone https://github.com/ciips-code/openemr-telesalud.git openemr
cd openemr
```
A continuación se deben configurar los parámetros de conexión a la base de datos, los siguientes comandos crean una copia del archivo genérico de conexiones y se edita el archivo nuevo.
```
cd openemr/sites/default
cp sqlconf.sample.php sqlconf.php
nano sqlconf.php
```
Se deben modificar los siguientes parámetros:
$host: la dirección del servidor de base de datos, para esta guía será ‘localhost’
* $port: el puerto en el que escucha el servidor de base de datos, para esta guía será ‘3306’
* $login: el nombre de usuario del usuario de base de datos del módulo, para esta guía será ‘openemr’
* $pass: contraseña del usuario de base de datos del módulo, para esta guía será ‘abc123’
* $dbase: nombre del esquema de base de datos del módulo, para esta guía será ‘openemr’
* $config: se debe ingresar ‘1’ para omitir el asistente de instalación de OpenEMR

Luego de guardar el archivo se debe crear una copia del archivo .env.example llamada .env en la raíz del módulo:
```
cd ../..
cp .env.example .env
nano .env
```
En este archivo se deben modificar los datos de conexión a la base de datos con los mismos datos que el archivo anterior, además se deben configurar otros parámetros:
* **VC_API_URL:** la URL base del submódulo frontend del módulo de telesalud, para esta guía será ‘https://vc.portaldepacientes.com’
* **VC_API_PORT:** el puerto del submódulo frontend del módulo de telesalud, para esta guía será ‘443’.
* **VC_API_TOKEN:** token obtenido previamente para utilizar la API del módulo de telesalud.

Con el siguiente comando se instalarán las dependencias del módulo con Composer composer install
OpenEMR requiere NPM para recrear algunos assets, se debe instalar NVM y luego NPM en su versión 16. Luego se instalan las dependencias de NPM para el proyecto y se recrean los assets:
```
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
export NVM_DIR="$HOME/.nvm"`
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
nvm install 16
nvm use 16
npm install
npm run build
```
A continuación se debe inicializar el esquema de base de datos para el módulo con las tablas y datos preexistentes, estos se encuentran en el directorio 
```
ciips/docker/sql cd ciips/docker/sql
```
Se debe ejecutar cada uno de los archivos sql y sql.gz en orden según la fecha presente en el nombre del archivo.
Para ejecutar archivos sql.gz modifique e ingrese el siguiente comando:
```
zcat archivo.sql.gz | mysql -u openemr -p openemr
```
Para ejecutar archivos sql modifique e ingrese el siguiente comando
```
mysql -u openemr -p openemr < archivo.sql
```
> **Nota:** debe utilizar el nombre de usuario y de esquema previamente creados, para esta guía ambos son ‘openemr’.

El módulo cuenta con directorios que deben ser escribibles por el usuario que ejecuta PHP-FPM y Nginx, por defecto es www-data. Con el siguiente comando se cambian los permisos de los directorios necesarios:
```
cd ../../../
sudo chown -R www-data:www-data sites/default/documents
```
Por último, se debe configurar Nginx para utilizar el módulo, para ello cree un nuevo archivo en /etc/nginx/sites-enabled llamado openemr.conf’. Se debe insertar el contenido de este gist en github, modificando los parámetros que sean necesarios, los cuales están comentados en el gist. Se deben modificar obligatoriamente los siguientes datos:

* server_name: dominio que apunta al submódulo, para esta guía se ingresa ‘openemr.portaldepacientes.com’. NOTA: este parámetro se encuentra dos veces en el archivo, se debe modificar ambos
* root: path que apunta a la carpeta public del submódulo. Para esta guía se ingresa ‘/opt/ops/openemr/public’
* ssl_certificate: ubicación del archivo de certificado, previamente copiado al servidor. Para esta guía se utiliza ‘/etc/ssl/private/openemr.crt’
* ssl_certificate_key: ubicación del archivo de clave del certificado, previamente copiado al servidor. Para esta guía se utiliza ‘/etc/ssl/private/openemr.key’

Para editar el archivo ingrese el siguiente comando:
```
sudo nano /etc/nginx/sites-enabled/openemr.conf
```
Por último, se debe comprobar que la configuración de Nginx sea correcta con el comando sudo nginx -t. Si la salida del comando indica que está correcto, se debe reiniciar el servicio de Nginx con el siguiente comando:
```
sudo /etc/init.d/nginx reload
```
Con estos pasos ya se encuentra desplegado el módulo de openemr. Puede comprobarlo navegando hacia el dominio configurado para tal caso.

# **Interoperabilidad FHIR**

Para mejorar la eficiencia y precisión en la gestión de datos de salud. Utilizamos el estándar FHIR (Fast Healthcare Interoperability Resources) en varios casos de uso clave:

**Integración de informes de estudios diagnósticos externos**
Recursos FHIR DocumentReference: Evaluamos y gestionamos los informes de estudios diagnósticos externos utilizando recursos FHIR DocumentReference. Esto requiere la implementación de nuevas operaciones POST y PUT para asegurar que los datos se integren de manera efectiva y segura en nuestros sistemas.

**Registro de vacunación**
Recurso FHIR Immunization: Para gestionar los registros de vacunación, utilizamos el recurso FHIR Immunization. Esto permite un seguimiento preciso y actualizado de las vacunas administradas a los pacientes. La implementación de nuevas operaciones POST y PUT es esencial para mantener la integridad y la actualidad de los registros de vacunación.

**Dispensación de medicamentos**
Recurso FHIR MedicationRequest, elemento “status”: En la gestión de la dispensación de medicamentos, utilizamos el recurso FHIR MedicationRequest, prestando especial atención al elemento “status”. Esto requiere la implementación de operaciones PUT y PATCH para actualizar el estado de las solicitudes de medicamentos de manera eficiente y precisa.

Toda la documentación de los endpoints se encuentra en [swagger](https://demo.portaldepacientes.com/swagger/index.html)

# **Módulo de integración FHIR personalizado de OpenEMR**

## Descripción general
El módulo personalizado para OpenEMR está diseñado para permitir una integración perfecta con un servidor FHIR externo, lo que permite la transformación y sincronización de registros clínicos. Este módulo se centra en convertir los datos de OpenEMR en recursos compatibles con FHIR y proporciona funcionalidad para interactuar con la operación `$apply` de FHIR en PlanDefinitions.

<p align="center"> 
<img src="https://github.com/user-attachments/assets/e56f519f-68a2-4e85-b712-088fb9fefbf7" width="75%" alt="Arquitectura">
</p>

## Características clave

### 1. Conectividad FHIR
- El módulo establece una conexión con un servidor FHIR externo mediante API RESTful. Esto permite a OpenEMR enviar y recibir recursos FHIR, lo que garantiza la interoperabilidad con otros sistemas que siguen el estándar FHIR R4.

### 2. Transformación de datos
- Los registros OpenEMR, como los datos demográficos de los pacientes, las condiciones clínicas y los procedimientos, se transforman en los recursos FHIR correspondientes. Las asignaciones de recursos principales incluyen:
- **Paciente**: asigna los datos de pacientes de OpenEMR al recurso `Paciente` de FHIR.
- **Condición**: asigna diagnósticos y condiciones clínicas de OpenEMR al recurso `Condición` de FHIR.
- **Procedimiento**: convierte procedimientos de OpenEMR en el recurso `Procedimiento` de FHIR.
- La transformación se maneja a través de un conjunto de reglas de asignación de datos personalizadas, lo que garantiza el cumplimiento del esquema de FHIR.

### 3. Carga de recursos de FHIR
- Después de la transformación, los recursos de FHIR se cargan automáticamente al servidor FHIR conectado.
- El módulo admite la creación y actualización de recursos en el servidor FHIR a través del método HTTP `PUT`.

### 4. Operación `$apply`
- El módulo es capaz de ejecutar la operación `$apply` de FHIR, específicamente dirigida a PlanDefinitions. Los usuarios pueden seleccionar un conjunto preconfigurado de PlanDefinitions desde la interfaz de OpenEMR.
- La operación `$r5.apply` permite que el sistema ejecute protocolos clínicos, planes de atención y flujos de trabajo según lo definido por los recursos PlanDefinition en el servidor FHIR. Esta operación garantiza que las vías clínicas y los flujos de trabajo de apoyo a la toma de decisiones se apliquen según reglas predefinidas.

## Instrucciones de instalación

Para instalar y configurar el módulo de integración FHIR personalizado de OpenEMR, siga estos pasos:

1. **Clonar el repositorio**:
Clonar el repositorio del módulo en el directorio del módulo personalizado de OpenEMR:
```bash
git clone https://github.com/ciips-code/openemr-cdss-smart.git /path/to/openemr/interface/modules/custom_modules/openemr-cdss-smart
```
2. **Iniciar sesión en OpenEMR**
- Abra su navegador web y navegue hasta su instancia de OpenEMR.
- Inicie sesión con sus credenciales.

3. **Instalar y habilitar el módulo**
- Una vez que haya iniciado sesión, vaya a **Administración** > **Administrar módulos**.
- Ubique el módulo recién clonado en la lista de módulos y haga clic en **Instalar**.
- Después de la instalación, habilite el módulo seleccionando **Habilitar**.

4. **Configurar parámetros del módulo**
- Vaya a **Administración** > **Globales** > **Módulos**.
- Busque el módulo Integración de FHIR en la lista y configure los siguientes parámetros:
- URL del servidor de FHIR
- Credenciales de autenticación (OAuth 2.0, claves API, etc.)
- Otras opciones de configuración, como la asignación de recursos y la configuración de PlanDefinition.
---

## **Manual de usuario**
En la siguiente sección se dispone de toda la información necesaria para utilizar la plataforma “All In One Telehealth Platform” de manera efectiva. 

### **Buscador de pacientes**
Para realizar la búsqueda de un paciente en la plataforma, sigue los siguientes pasos
Haz clic en la opción "Buscador de pacientes" ubicada en la parte superior.
Realiza la búsqueda del paciente utilizando criterios como su nombre, tipo de documento y otros datos relevantes.
El sistema mostrará los resultados coincidentes con los criterios de búsqueda.
Selecciona al paciente deseado de la lista de resultados para acceder a sus datos

1. Haz clic en la opción "Buscador de pacientes" ubicada en la parte superior.
2. Realiza la búsqueda del paciente utilizando criterios como su nombre, tipo de documento y otros datos relevantes.
3. El sistema mostrará los resultados coincidentes con los criterios de búsqueda.
4. Selecciona al paciente deseado de la lista de resultados para acceder a sus datos

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/2cf9debd-f5ca-47b8-b963-c51cec77ded9" width="75%" alt="Descripción de la imagen">
</p>

### **Alta de pacientes**
Para agregar un nuevo paciente a la plataforma “All In One Telehealth Platform”, se debe realizar clic en "Añadir nuevo paciente". Esta opción permitirá agregar un nuevo paciente a la plataforma, donde se podrá ingresar su información personal y datos relevantes en cada una de las secciones: 
* Sección “Quién”: se deben completar los datos del paciente, como campos obligatorios, se incluye Nombre, Apellido, Nombre de nacimiento, Fecha de nacimiento, Sexo, tipo y número de documento
* Sección “Contacto”: opcionalmente se pueden completar los datos de contacto como por ejemplo Dirección, Teléfonos de contacto. 
* Sección “Opciones”: se puede completar información adicional sobre el proveedor de salud. Estos campos son opcionales.

Una vez completados los datos, se debe seleccionar “Crear Paciente nuevo” y confirmar su creación para finalizar con el alta del paciente.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/d8a2334a-9b72-4c45-9dab-88265cfb7922" width="75%" alt="Descripción de la imagen">
</p>

### **Alta de Usuario**

Para dar de alta un usuario en la plataforma “All In One Telehealth Platform”, se deben seguir los siguientes pasos:
1. En el banner superior, realizar clic en la opción "Administrativo".
2. Seleccionar "Usuarios" y hacer clic en ella.
<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/c5608f2d-5805-4002-a308-afd537075f83" width="50%" alt="Descripción de la imagen">
</p>
3. Seleccionar el botón "Añadir usuario" para iniciar el proceso de creación de un nuevo usuario.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/b382e413-0e43-4f52-84b4-d3ec6f95447d" width="40%" alt="Descripción de la imagen">
</p>
     4. Completar todos los datos correspondientes del usuario en los campos proporcionados. Esto incluye el perfil de acceso y la contraseña que debe cumplir con los requisitos mínimos (contener al menos un número, una letra minúscula, una mayúscula y un carácter especial), entre otros. Aclaración: en el campo “contraseña de su usuario”, se debe completar la contraseña con la cual se accedió a la plataforma.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/52519199-b8eb-4720-be1e-d9752d123739" width="40%" alt="Descripción de la imagen">
</p>
5. Al haber completado todos los campos, se debe hacer clic en "Guardar" para crear el usuario. Esto finalizará el proceso de alta y el usuario quedará registrado en la plataforma con los datos y perfil de acceso especificados.

### **Alta de Agenda del profesional**
Para dar de alta la agenda del profesional una vez creado el profesional en la plataforma “All In One Telehealth Platform For The Americas”, se deben seguir los siguientes pasos:
1. En el banner superior, realizar clic en la opción "Agenda".
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/4981c9ed-bcaa-4b4a-a6f1-9a80f53c7f9d" width="40%" alt="Descripción de la imagen">
</p>
2. Realizar clic en el signo (+), en el cual realizando se visualizará un pop up, con solapas de proveedor y paciente.

3. Seleccionar la solapa proveedor, completar con datos que corresponden para la generación de la agenda, ya sea para disponibilidad de consultas, cargar horas de almuerzo o vacaciones, etc.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/b1c8b6f7-0a70-414c-84ce-49d57f366562" width="33%" alt="Descripción de la imagen">
</p>
4. Una vez completado el formulario, realizar clic en Guardar, y se visualizará en agendas la disponibilidad de agendas para atención de consultas o bloqueos en caso de vacaciones, etc.

### **Agenda de Turno para paciente**

Para dar un turno para un paciente en la agenda del profesional en la plataforma “All In One Telehealth Platform”, se deben seguir los siguientes pasos:
1. En el banner superior, realizar clic en la opción "Agenda".
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/7059dac7-34d9-4abf-98fe-489dfdb91b56" width="30%" alt="Descripción de la imagen">
</p>
2. Realizar clic en el signo (+), en el cual realizando se visualizará un pop up, con solapas de proveedor y paciente.
3. Seleccionar la solapa paciente, debe seleccionar el paciente al cual desea generar el turno, el cual le saldrá un pop up donde podrá buscar por apellido, ID.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/091d39cb-72d9-4bd0-996c-57dd6b5fdfdd" width="50%" alt="Descripción de la imagen">
</p>
4. Una vez seleccionado el paciente, completar con datos que corresponden para la generación de los turnos según disponibilidad, seleccionar el paciente y el profesional, el inicio de fecha de la solicitud del turno.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/a67b2fa2-b3f4-4399-83ab-03054ded65fa" width="50%" alt="Descripción de la imagen">
</p>
5. Realice clic en Buscar disponibilidad, donde visualizará la oferta de turnos por el profesional, y seleccione el que considere, podría ingresar desde qué fecha desea buscar el turno, y por cuantos días y hacer clic en buscar.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/f6671c30-09a2-4a96-85bf-64fedca0af42" width="50%" alt="Descripción de la imagen">
</p>
6. Una vez seleccionado el turno, realizar clic en guardar, y reservará en agenda al profesional el turno otorgado al paciente.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/64e8cee8-c70b-49e8-8578-41ee2d2248b4" width="25%" alt="Descripción de la imagen">
</p>

### **Registro de evolución**
Para realizar un registro de evolución en la plataforma “All In One Telehealth Platform”, sigue estos pasos:
* Acceder al perfil del paciente desde la agenda haciendo clic en el nombre o a través del buscador de pacientes.
* Crear una nueva visita o acceder a una visita ya existente desde el histórico de visitas
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/2c309391-83a4-4014-81a9-1c239947eac8" width="50%" alt="Descripción de la imagen">
</p>

* En caso de crear una nueva visita, el sistema informará si existe una visita ya agendada y dispondrá una alerta para registrar sobre la misma. En caso de que el registro corresponda a la visita ya agendada, se debe seleccionar en “cancelar” para abrirla, de lo contrario se hará clic en “Aceptar” para crear una nueva.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/5470082a-f98e-4012-82dc-ddb05982aefc" width="33%" alt="Descripción de la imagen">
</p>

* Al ingresar a la Visita se puede registrar en los diferentes formularios disponibles según corresponda: Nota Clínica, SOAP, Signos Vitales, Dispositivos, Enfermedades no Transmisibles.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/eabdc239-3cb2-436d-bbab-aba780adf372" width="50%" alt="Descripción de la imagen">
</p>

**Nota Clínica:** en este registro de evolución se deben completar los siguientes campos:

* Fecha y Hora: ingresar la fecha y hora de la atención
* Tipo de Nota Clínica: por defecto aparece “Evolución médica”, puede modificarse a “Nota de enfermería”
* Categoría: correspondiente al tipo de atención, por defecto aparece “Consulta Médica Presencial”, puede modificarse a “Teleconsulta Programada” o “Segunda opinión”
* Evolución/Nota: campo de texto libre disponible para ingresar el registro correspondiente a la atención.
* Al finalizar el registro seleccionar “Guardar”
La Nota Clínica queda guardada dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/adb19911-d83b-4436-a7eb-403d3cd0d9ea" width="50%" alt="Descripción de la imagen">
</p>

  - **SOAP** formulario disponible para registrar la evolución de forma estructurada en cuatro secciones:
    - Subjetivo: registrar lo que informa el paciente
    - Objetivo: registrar los hallazgos que se obtienen en el examen físico y los resultados de procedimientos y pruebas 
    - Evaluación: registrar el análisis realizado junto con los diagnósticos confirmados, presuntivos y/o descartados
    - Plan: registrar la conducta que se tomará con el paciente
    - Al finalizar el registro seleccionar “Guardar”
    - El registro del formulario SOAP queda guardado dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ce0f8b69-d235-4754-b0bd-4455afcbf9a1" width="50%" alt="Descripción de la imagen">
</p>

**Signos Vitales**: dentro de este formulario se pueden registrar de forma estructurada los signos vitales del paciente ingresando los valores y su estado de acuerdo con los rangos de normalidad establecidos. Una vez guardado, el registro quedará dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el formulario realizado.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ba6a4657-0311-491d-b080-fcfb2c83dfc2" width="50%" alt="Descripción de la imagen">
</p>

**Dispositivos**: dentro de este formulario se puede registrar el resultado obtenido en los dispositivos utilizados para la evaluación del paciente. Una vez guardado, el registro quedará dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el formulario realizado.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/536b14a9-7545-4de1-a493-581010a77a6d" width="50%" alt="Descripción de la imagen">
</p>

**Enfermedades no transmisibles (ENT)**:  este es un formulario para registrar sobre las ENT de forma estructurada. Se compone de 4 secciones. Para acceder a cada una se debe tildar en la casilla de selección correspondiente, consecuentemente se expande el contenido y se habilitan los campos para completar (al destildar la casilla de selección, la información se comprime). El registro del formulario de ENT queda guardado dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.

## Prescripciones

Para emitir una nueva prescripción, simplemente realice clic en “Prescripciones”.

<p align="center">
<img src="https://github.com/user-attachments/assets/17e68193-f627-4e14-9c3d-7c9ea509a3a8" width="50%" alt="paciente prescripcion">
</p>

En esta sección, podrá visualizar y gestionar todas las prescripciones asociadas a su perfil de paciente. Esto incluye la capacidad de editar prescripciones existentes o agregar nuevas según sea necesario.

<p align="center">
<img src="https://github.com/user-attachments/assets/1120931f-bdf4-4e9b-8774-92c5d926c3f7" width="45%" alt="Edición de prescripcion">
</p>

Para crear una nueva prescripción, primero seleccione el fármaco de la lista. Luego, complete todos los campos requeridos con la información pertinente. Una vez completado este proceso, haga clic en “Guardar” para finalizar y emitir la prescripción.

<p align="center">
<img src="https://github.com/user-attachments/assets/cf90c2b1-5b2f-4c94-8027-f3f154a8cc6c" width="45%" alt="Crear prescripción">
</p>

Para descargar o generar una copia en PDF de su receta, haga clic en el botón “Descargar en PDF”. Si prefiere imprimir la receta, puede optar por generar una versión en HTML haciendo clic en “Generar para impresión”

<p align="center">
<img src="https://github.com/user-attachments/assets/331f4247-4d5c-48b8-8ef4-3fce08b5a1ec" width="45%" alt="PDF prescripción">
</p>

##  Ordenes

Para solicitar órdenes para el paciente, debe hacer clic en “Orden de Procedimiento”. Esta opción se visualizará cuando esté asociada a la visita.

<p align="center">
<img src="https://github.com/user-attachments/assets/fed569bf-3d66-4d4e-a695-49c5caf17ee0" width="45%" alt="Orden de Procedimiento">
</p>

Una vez en la sección de órdenes, utilice el buscador para seleccionar la práctica que desea solicitar. También puede hacer clic en “Diagnóstico” para asociar la práctica a un diagnóstico. Una vez finalizado, haga clic en “Guardar”.

<p align="center">
<img src="https://github.com/user-attachments/assets/7df62f35-591d-4aab-95fb-2346c505593b" width="45%" alt="Orden">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/463c6d67-c497-46ab-8789-9aff5dc00092" width="45%" alt="ordenes">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/e1c6cfa0-46c9-4413-8419-e76c24d9b500" width="45%" alt="Seccionar procedimiento">
</p>

## Farmacia

**Acceso stock de Farmacia**
Para acceder al stock de farmacia, seleccionar inventario y luego “Gerencia”, una vez haciendo clic visualizara el listado de medicamentos dados de alta y con sus stock respectivos.

<p align="center">
<img src="https://github.com/user-attachments/assets/dc278451-f8d9-4f65-85ce-da725f8fb782" width="55%" alt="stock farmacia">
</p>

Se visualiza todo el listaado de medicamentos y en la parte inferior se encuentra la opción para añadir medicamentos.

<p align="center">
<img src="https://github.com/user-attachments/assets/336c30ad-179e-4198-9983-158de576cc2b" width="55%" alt="Farmacia añadir medicamentos">
</p>

**Añadir Medicamento**

Para incorporar un nuevo medicamento al sistema, es necesario completar toda la información relacionada con el mismo, incluyendo el nombre del fármaco entre otros detalles. Una vez que haya rellenado todos los campos, haga clic en “Añadir” para registrar el medicamento.

<p align="center">
<img src="https://github.com/user-attachments/assets/e70ffb23-53b4-4fff-8cb3-ba40c9ddc659" width="55%" alt="PDF prescripción">
</p>

**Añadir Stock de Medicamentos**

Para incrementar el stock, seleccione primero el medicamento al cual desea añadir unidades. Al hacer clic, aparecerá una ventana emergente con los campos necesarios para actualizar la información. Complete los datos requeridos y, luego, haga clic en “Añadir” para confirmar la adición del stock al sistema
<p align="center">
<img src="https://github.com/user-attachments/assets/a2ef8a78-dfbf-4e5a-8869-3ad5a64f475c" width="55%" alt="Añadir stock">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/c1776d40-e23d-40f8-9a71-a223c07f1dc3" width="55%" alt="Alta de stock medicamento">
</p>

### **Teleconsulta**
Al agendar una teleconsulta se genera un enlace de acceso. En la agenda se podrá visualizar el estado del turno de los pacientes modificándose a “@ llegado” en aquellos pacientes que estén aguardando en la sala de espera virtual.

* Para acceder a la Teleconsulta se debe seleccionar el enlace correspondiente a “Profesional”
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/bec2ee5a-5370-4ce8-97c9-4020c931c3ff" width="45%" alt="Descripción de la imagen">
</p>

* Se abrirá una nueva ventana en donde transcurrirá la teleconsulta. Para ingresar se debe seleccionar “Entrar a la reunión” y habilitar el micrófono y la cámara para la plataforma. Aclaración: Luego de haber accedido se debe esperar unos minutos a que el paciente ingrese a la teleconsulta.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/5b914c2e-d793-4375-ae48-9d961005f05d" width="33%" alt="Descripción de la imagen">
</p>

* Durante la Teleconsulta se habilitan distintas funcionalidades que pueden ser utilizadas:

  * Funcionalidad de archivos adjuntos: esta opción permite compartir y enviar archivos relevantes durante la Teleconsulta, como resultados de pruebas médicas, imágenes u otros documentos necesarios para el seguimiento del paciente.

  * Campo de evolución para registrar la atención realizada: en esta sección se puede documentar los síntomas, diagnóstico, recomendaciones y cualquier otra información relevante relacionada con la consulta.

  * Funcionalidad de chat:  esta funcionalidad puede ser utilizada en caso de interrupciones en el audio de la videollamada.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/8eb3b4bd-68b3-42ab-bc2d-ae5e93dc2709" width="50%" alt="Descripción de la imagen">
</p>

* Intercambio de archivos mediante funcionalidad de adjuntos: en la sección derecha de la pantalla se puede visualizar los archivos que adjunta el paciente, se pueden descargar haciendo clic en el nombre.

* Para adjuntar y enviar un archivo al paciente se debe hacer clic en “Cargar archivo”. Se abrirá una ventana en la cual se debe seleccionar el archivo que se desea enviar desde la funcionalidad “Examinar” y luego agregar una descripción al documento elegido.

* Luego de agregar la descripción y seleccionar el archivo, hacer clic en “Cargar”. El paciente ya podrá visualizar el documento en el listado de archivos debajo del nombre del profesional. (Ante error de selección de archivo, se debe hacer clic en “Cancelar” y volver a comenzar)

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/cd8949ab-43fc-4d6f-b295-2fa1e7d088d2" width="60%" alt="Descripción de la imagen">
</p>

* Campo de evolución: se habilita un campo de texto para ingresar la evolución de la atención realizada a la teleconsulta. Al finalizar la videollamada esta información migrará de forma automática a la HCE del paciente.

* En la sección inferior de la pantalla se disponen diferentes botones para habilitar y deshabilitar la cámara y el micrófono, la funcionalidad de Chat y el botón para finalizar la teleconsulta.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/826649a4-3fd5-46b6-9205-ac6430f93cfd" width="33%" alt="Descripción de la imagen">
</p>

* Funcionalidad de Chat: Al seleccionar el ícono de chat se habilita una ventana para intercambiar mensajes con el paciente.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/594932ac-4de7-4790-a292-a7f823f4eded" width="50%" alt="Descripción de la imagen">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/092456c9-07c8-41dc-8509-1efebe73d985" width="33%" alt="Descripción de la imagen">
</p>

* Una vez finalizada la teleconsulta, se debe seleccionar el botón de finalizar la videollamada. Finalmente, después de haber completado la evolución, hacer clic en el botón "Concluir la visita de Telesalud”.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/092456c9-07c8-41dc-8509-1efebe73d985" width="33%" alt="Descripción de la imagen">
</p>

* Al acceder a la Historia Clínica del paciente, se habrá generado un encuentro de Teleconsulta en el cual habrán migrado los registros realizados en la Plataforma donde se realizó la videollamada.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/966d0e6a-56eb-46cd-a9d4-e043eb9a1f0d" width="50%" alt="Descripción de la imagen">
</p>

## **Inmunizaciones**

Para visualizar las inmunizaciones del paciente, accede a la vista general. En esta sección, encontrarás el apartado de inmunizaciones, donde podrás ver los registros previos y también agregar nuevos registros.

<p align="center">
<img src="https://github.com/user-attachments/assets/fe10c2d8-eba9-4ce5-b9f7-ece7e455d813" width="50%" alt="Inmunizaciones">
</p>

Para agregar registro debe realizar clic en codigo de inmunizacion donde visualizara todas las vacunas para poder registrar en la Historia Clínica. Se pueden completar todos los campos y finalmente guardar.

<p align="center">
<img src="https://github.com/user-attachments/assets/8f957bbb-3e6a-4879-8ee4-d2a3126087c9" width="50%" alt="Alta de Inmunizacion">
<img src="https://github.com/user-attachments/assets/6cf74b04-2201-4de2-87cc-f5e571fe722c" width="50%" alt="Inmunizaciones">
</p>

En la sección de documentos se puede visualizar los registros externos de inmunizaciones asociadas al paciente.

<p align="center">
<img src="https://github.com/user-attachments/assets/b313a7c7-7838-4486-846c-362ef5d3b0b6" width="50%" alt="Inmunizaciones">
</p>

## **Módulo de Smart Guidlines basado en HAPI FHIR**

Para configurar Smart Guidelines, debe acceder a la sección “Administrativo” y luego a “Globales”. Posteriormente, diríjase al “Módulo personalizado CDSS”. Complete el campo “Identificadores de PlanDefinition (separados por comas)” y marque la opción “Marcar automáticamente las órdenes de procedimiento pendientes como en curso”.

<p align="center">
<img src="https://github.com/user-attachments/assets/6531d5c3-e3b4-41fe-8b41-61977dd21717" width="60%" alt="CDSS">
</p>

**Sistema CDSS**

Para acceder al Sistema de Soporte a la Toma de Decisiones, haga clic en el botón de CDS. A continuación, verá la selección del plan; seleccione el plan deseado y luego haga clic en “Ejecutar”. Aquí podrá visualizar las recomendaciones asociadas al paciente según su edad, sexo y problemas registrados.

<p align="center">
<img src="https://github.com/user-attachments/assets/dedae39c-f68b-4963-b1be-92f21b99c7f1" width="55%" alt="Smart CDSS">
<img src="https://github.com/user-attachments/assets/0065beb3-a93c-4f30-9181-b4f7c109c6ba" width="45%" alt="CDSs seleccion">
<img src="https://github.com/user-attachments/assets/f004d784-85dc-4664-8d91-4492f8bf1c25" width="45%" alt="Recomendaciones">
</p>


## Portal de Pacientes
**Inicio de Sesión:**
Para ingresar al portal, utilice el correo electrónico asociado a su Historia Clínica Electrónica (HCE) junto con su contraseña personal.

<p align="center">
<img src="https://github.com/user-attachments/assets/65ba75de-792e-4e19-b81a-9f0ed0bc3144" width="50%" alt="Login Portal de pacientes">
</p>

**Mi Perfil**

Para consultar sus datos personales, haga clic en el menú desplegable que se encuentra junto a su nombre y seleccione “Mi Perfil”

<p align="center">
<img src="https://github.com/user-attachments/assets/13c16352-6e42-4e7e-a936-a9b108769e05" width="50%" alt="Mi perfil portal">
</p>

**Mis Mensajes**

Al seleccionar “Mis Mensajes”, podrá ver todos los mensajes recibidos y enviados.
<p align="center">
<img src="https://github.com/user-attachments/assets/52cdbc64-7eaa-4ae1-9071-1dc36a455777" width="50%" alt="MIes mensajes portal">
</p>

Usted tiene la opción de crear mensajes dirigidos al centro de atención directamente desde su área personal.

<p align="center">
<img src="https://github.com/user-attachments/assets/b4a41755-8856-486d-bc5a-596e7df4f221" width="50%" alt="Mensajes portal">
</p>

**Mi Tablero**

Aquí podrá visualizar las prescripciones realizadas por el profesional y la lista de problemas de salud registrados

<p align="center">
<img src="https://github.com/user-attachments/assets/8ed5cddf-865c-47d7-9a04-9d8b9ba4b55d" width="50%" alt="Tablero portal">
</p>

**Mis Citas**

En esta sección, podrá ver todas las citas programadas. Al hacer clic en “Ir a videoconsulta”, accederá al enlace de la teleconsulta, que estará activo únicamente durante el horario establecido para su cita.

<p align="center">
<img src="https://github.com/user-attachments/assets/0fa6b67b-a9c4-4338-a0d9-785a7d0e3463" width="50%" alt="Chat portal">
</p>

**Chat**

La aplicación dispone de un sistema de mensajería instantánea que le permite interactuar directamente con los profesionales de la salud

<p align="center">
<img src="https://github.com/user-attachments/assets/cdb015c4-3cc6-4f7c-8836-69c351e72a70" width="50%" alt="Mensajes portal">
</p>

## **Portal de Pacientes**
Para acceder al portal de pacientes, debe ingresar al módulo correspondiente. El correo electrónico del usuario debe estar asociado al paciente para que se le otorguen el usuario y la contraseña necesarios para el acceso.

<p align="center">
<img src="https://github.com/user-attachments/assets/ca7faee2-2d33-42c6-b0fc-451399c00f5f" width="50%" alt="Acceso al portal">
</p>

Al ingresar con el usuario y contraseña visualizara el panel general, en el nombre de usuario debe realizar un clic y seleccionar la opción de panel de paciente, donde visualizara los registros de medicamentos, problemas, Alergias registradas en la Historia Clinica del paciente.

<p align="center">
<img src="https://github.com/user-attachments/assets/35271129-4b0e-4694-9be5-f4eea91bd1c6" width="50%" alt="Dashboard">
<img src="https://github.com/user-attachments/assets/7d40624e-c325-4a49-a6b8-3b67a3a52112" width="50%" alt="Alergias">
</p>

**Visualización de citas agendadas**

Para visualizar las citas agendadas en la Historia Clinica debe realizar clic en citas donde visualizara todas las citas agendadas para el paciente con fecha / hora y el link de acceso a la teleconsulta.

<p align="center">
<img src="https://github.com/user-attachments/assets/35bbe767-eab1-49be-bedb-a7ef1b65207f" width="50%" alt="Citas">
<img src="https://github.com/user-attachments/assets/b438da3f-3d04-410c-b597-49dbfe51476f" width="50%" alt="Agendar cita portal">
</p>
---

## **Documentación de Referencia**
* [https://nginx.org/en/docs/](https://nginx.org/en/docs/)
* [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)
* [https://github.com/ciips-code/](https://github.com/ciips-code/)
* [https://github.com/ciips-code/ciips-telesalud/](https://github.com/ciips-code/ciips-telesalud/)
* [https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-quickstart/](https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-quickstart/)
* [https://laravel.com/docs/9.x](https://laravel.com/docs/9.x)
* [https://www.open-emr.org/wiki/index.php/OpenEMR_Wiki_Home_Page](https://www.open-emr.org/wiki/index.php/OpenEMR_Wiki_Home_Page)
* [https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm)
* [https://github.com/ciips-code/openemr-cdss-smart](https://github.com/ciips-code/openemr-cdss-smart)