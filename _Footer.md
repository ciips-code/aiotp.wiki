# **Tabla de contenidos:**

- [Introducción](#Introducción)
- [Beneficios de código abierto](#Beneficios-de-código-abierto)
- [Soluciones Elegidas](#Soluciones-Elegidas)
- [Manual de Usuario](#Manual-de-Usuario)
  - [Buscador de pacientes](#Buscador-de-pacientes)
  - [Alta de pacientes](#Alta-de-pacientes)
  - [Alta de Usuario](#Alta-de-Usuario)
  - [Alta de Agenda del profesional](#Alta-de-Agenda-del-profesional)
  - [Agenda de Turno para paciente](#Agenda-de-Turno-para-paciente)
  - [Registro de evolución](#Registro-de-evolución)
- [Teleconsulta](#Teleconsulta)

# **Introducción**
&quot;**All In One Telehealth Platform**&quot; es una plataforma desarrollada por la Organización Panamericana de la Salud (OPS) para implementar un bien público digital en América Latina y el Caribe. Se enfoca en registro clínico electrónico y telesalud, con el objetivo de facilitar el acceso a la atención médica. La plataforma utiliza código abierto y busca mejorar la atención y seguimiento de pacientes con enfermedades no transmisibles. Además, permite a profesionales de salud en áreas remotas realizar evaluaciones avanzadas y derivar pacientes a centros adecuados. Financiada por el Gobierno de los Estados Unidos, está en fase de prueba en varios países de la región.
Su implementación busca mejorar la calidad de la atención médica, promover la equidad en el acceso a los servicios de salud y brindar una atención más efectiva a las personas y comunidades de América Latina y el Caribe.

# **Beneficios de código abierto**
Los componentes de código abierto son programas cuyo código fuente está disponible públicamente y puede ser modificado, distribuido y utilizado libremente. Este enfoque fomenta la colaboración, la personalización y la mejora continua del software. En el ámbito de la salud, las soluciones de código abierto permiten adaptar sistemas a las necesidades específicas de cada país y mejorar la calidad de la atención médica. Además, la transparencia y seguridad se logran al permitir que los especialistas analicen y auditen los códigos fuente.

# **Soluciones Elegidas**
La plataforma **“All In One Telehealth Platform”** se basa en OpenEMR y Jitsi Meet como soluciones de código abierto.

* **OpenEMR** es ampliamente utilizado para el registro clínico electrónico, ofreciendo una solución integral para la gestión de registros médicos y programación de citas. Además, permite la personalización según los requisitos específicos de cada país.
* **Jitsi Meet** es relevante para la telesalud, permitiendo consultas médicas en línea, conferencias médicas y colaboración remota entre profesionales de la salud. Ambas soluciones son fáciles de usar, escalables y seguras para entornos médicos.

La elección de estas soluciones se basa en su integración, amplia adopción y confianza en su funcionalidad y seguridad. La implementación de esta plataforma con componentes de código abierto fortalece la flexibilidad, adaptabilidad, transparencia y colaboración, mejorando la atención médica y promoviendo el acceso equitativo a los servicios de salud en América.

# **Manual de Despliegue**

## **Requerimientos Minimos **

Los requerimientos variarán de acuerdo a la cantidad esperada de usuarios, lo más importante a tener en cuenta es la cantidad de teleconsultas simultáneas esperadas. Si bien Jitsi hace el mayor esfuerzo posible en mantener una conexión P2P en videoconferencias, se espera que en algunos casos esto no sea posible, por lo que se debe estimar cierta capacidad de red por cada llamada. Esto variará de acuerdo a las condiciones de los usuarios. En resumen, los requerimientos mínimos son los siguientes.
Un servidor o VPS con 2 o 4 núcleos dedicados, al menos 2 GB de RAM (como se mencionó anteriormente, esto variará de acuerdo al uso que se le dé)
Un dominio con 3 subdominios cuyos registros DNS A apuntan a la IP del servidor,
Certificados SSL para los tres subdominios.
Conocimientos intermedios o avanzados de Linux.

## **Proceso de Despliegue**

En esta guía se toma como escenario un servidor con una instalación limpia de Ubuntu 22.04. Se cuenta con un usuario con permisos de sudo. La guía solamente aborda la seguridad de los módulos a desplegar, la seguridad del servidor es responsabilidad del administrador y excede el enfoque de esta guía. Los únicos puertos que requieren estar abiertos a internet son los siguientes:
* TCP
** 80 (http)
** 443 (https)
* UDP
** 10000 (Jitsi videobridge, en caso de instalar módulo de telesalud)
Esta guía describe los comandos necesarios para una instalación estándar de los módulos en el ambiente descrito anteriormente. Los comandos pueden variar si el entorno no es el mismo o existen otros requerimientos para el despliegue, por lo que es deseable que se posean conocimientos en Linux y las tecnologías utilizadas. Los módulos de OpenEMR y telesalud son independientes, por lo que es posible omitir el despliegue de uno de ellos si no se lo va a utilizar.
Debido a que múltiples servicios requieren de los puertos http y https se utiliza un reverse proxy basado en Nginx que enruta el tráfico en base al dominio solicitado y PHP-FPM que ejecuta los scripts PHP en caso de ser necesario. El siguiente diagrama muestra gráficamente la estructura de la solución desplegada: Figura 1.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/d2ded692-55ee-4614-ad68-bbe2ec240144" width="75%" alt="Descripción de la imagen">
</p>









# **Manual de usuario**
En la siguiente sección se dispone de toda la información necesaria para utilizar la plataforma “All In One Telehealth Platform” de manera efectiva. 

## **Buscador de pacientes**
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

## **Alta de pacientes**
Para agregar un nuevo paciente a la plataforma “All In One Telehealth Platform”, se debe realizar clic en "Añadir nuevo paciente". Esta opción permitirá agregar un nuevo paciente a la plataforma, donde se podrá ingresar su información personal y datos relevantes en cada una de las secciones: 
* Sección “Quién”: se deben completar los datos del paciente, como campos obligatorios, se incluye Nombre, Apellido, Nombre de nacimiento, Fecha de nacimiento, Sexo, tipo y número de documento
* Sección “Contacto”: opcionalmente se pueden completar los datos de contacto como por ejemplo Dirección, Teléfonos de contacto. 
* Sección “Opciones”: se puede completar información adicional sobre el proveedor de salud. Estos campos son opcionales.

Una vez completados los datos, se debe seleccionar “Crear Paciente nuevo” y confirmar su creación para finalizar con el alta del paciente.

<p align="center"> 
<img src="https://github.com/ciips-code/aiotp/assets/94637812/d8a2334a-9b72-4c45-9dab-88265cfb7922" width="75%" alt="Descripción de la imagen">
</p>

## **Alta de Usuario**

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

## **Alta de Agenda del profesional**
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

## **Agenda de Turno para paciente**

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
## **Registro de evolución**
Para realizar un registro de evolución en la plataforma “All In One Telehealth Platform”, sigue estos pasos:
1. Acceder al perfil del paciente desde la agenda haciendo clic en el nombre o a través del buscador de pacientes
2. Crear una nueva visita o acceder a una visita ya existente desde el histórico de visitas
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/2c309391-83a4-4014-81a9-1c239947eac8" width="50%" alt="Descripción de la imagen">
</p>
3. En caso de crear una nueva visita, el sistema informará si existe una visita ya agendada y dispondrá una alerta para registrar sobre la misma. En caso de que el registro corresponda a la visita ya agendada, se debe seleccionar en “cancelar” para abrirla, de lo contrario se hará clic en “Aceptar” para crear una nueva.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/5470082a-f98e-4012-82dc-ddb05982aefc" width="33%" alt="Descripción de la imagen">
</p>
4. Al ingresar a la Visita se puede registrar en los diferentes formularios disponibles según corresponda: Nota Clínica, SOAP, Signos Vitales, Dispositivos, Enfermedades no Transmisibles.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/eabdc239-3cb2-436d-bbab-aba780adf372" width="50%" alt="Descripción de la imagen">
</p>
a. Nota Clínica: en este registro de evolución se deben completar los siguientes campos:

* Fecha y Hora: ingresar la fecha y hora de la atención
* Tipo de Nota Clínica: por defecto aparece “Evolución médica”, puede modificarse a “Nota de enfermería”
* Categoría: correspondiente al tipo de atención, por defecto aparece “Consulta Médica Presencial”, puede modificarse a “Teleconsulta Programada” o “Segunda opinión”
* Evolución/Nota: campo de texto libre disponible para ingresar el registro correspondiente a la atención
* Al finalizar el registro seleccionar “Guardar”
* La Nota Clínica queda guardada dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.

<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/adb19911-d83b-4436-a7eb-403d3cd0d9ea" width="50%" alt="Descripción de la imagen">
</p>
b. SOAP formulario disponible para registrar la evolución de forma estructurada en cuatro secciones:
   i. Subjetivo: registrar lo que informa el paciente
   ii. Objetivo: registrar los hallazgos que se obtienen en el examen físico y los resultados de procedimientos y pruebas 
   iii. Evaluación: registrar el análisis realizado junto con los diagnósticos confirmados, presuntivos y/o descartados
   iv. Plan: registrar la conducta que se tomará con el paciente
   v. Al finalizar el registro seleccionar “Guardar”
   vi. El registro del formulario SOAP queda guardado dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ce0f8b69-d235-4754-b0bd-4455afcbf9a1" width="50%" alt="Descripción de la imagen">
</p>
c.Signos Vitales – dentro de este formulario se pueden registrar de forma estructurada los signos vitales del paciente ingresando los valores y su estado de acuerdo con los rangos de normalidad establecidos. Una vez guardado, el registro quedará dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el formulario realizado.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/ba6a4657-0311-491d-b080-fcfb2c83dfc2" width="50%" alt="Descripción de la imagen">
</p>
d.Dispositivos – dentro de este formulario se puede registrar el resultado obtenido en los dispositivos utilizados para la evaluación del paciente. Una vez guardado, el registro quedará dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el formulario realizado.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/536b14a9-7545-4de1-a493-581010a77a6d" width="50%" alt="Descripción de la imagen">
</p>
e. Enfermedades no transmisibles (ENT) – este es un formulario para registrar sobre las ENT de forma estructurada. Se compone de 4 secciones. Para acceder a cada una se debe tildar en la casilla de selección correspondiente, consecuentemente se expande el contenido y se habilitan los campos para completar (al destildar la casilla de selección, la información se comprime). El registro del formulario de ENT queda guardado dentro de la visita seleccionada. En caso de ser necesario, es posible modificar el registro realizado.

# **Teleconsulta**
Al agendar una teleconsulta se genera un enlace de acceso. En la agenda se podrá visualizar el estado del turno de los pacientes modificándose a “@ llegado” en aquellos pacientes que estén aguardando en la sala de espera virtual.
1. Para acceder a la Teleconsulta se debe seleccionar el enlace correspondiente a “Profesional”
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/bec2ee5a-5370-4ce8-97c9-4020c931c3ff" width="45%" alt="Descripción de la imagen">
</p>
2. Se abrirá una nueva ventana en donde transcurrirá la teleconsulta. Para ingresar se debe seleccionar “Entrar a la reunión” y habilitar el micrófono y la cámara para la plataforma. Aclaración: Luego de haber accedido se debe esperar unos minutos a que el paciente ingrese a la teleconsulta.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/5b914c2e-d793-4375-ae48-9d961005f05d" width="33%" alt="Descripción de la imagen">
</p>
3. Durante la Teleconsulta se habilitan distintas funcionalidades que pueden ser utilizadas:
   a. Funcionalidad de archivos adjuntos: esta opción permite compartir y enviar archivos relevantes durante la Teleconsulta, como resultados de pruebas médicas, imágenes u otros documentos necesarios para el seguimiento del paciente.
   b. Campo de evolución para registrar la atención realizada: en esta sección se puede documentar los síntomas, diagnóstico, recomendaciones y cualquier otra información relevante relacionada con la consulta.
   c. Funcionalidad de chat:  esta funcionalidad puede ser utilizada en caso de interrupciones en el audio de la videollamada.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/8eb3b4bd-68b3-42ab-bc2d-ae5e93dc2709" width="50%" alt="Descripción de la imagen">
</p>
4. Intercambio de archivos mediante funcionalidad de adjuntos: en la sección derecha de la pantalla se puede visualizar los archivos que adjunta el paciente, se pueden descargar haciendo clic en el nombre.
5. Para adjuntar y enviar un archivo al paciente se debe hacer clic en “Cargar archivo”. Se abrirá una ventana en la cual se debe seleccionar el archivo que se desea enviar desde la funcionalidad “Examinar” y luego agregar una descripción al documento elegido.
6. Luego de agregar la descripción y seleccionar el archivo, hacer clic en “Cargar”. El paciente ya podrá visualizar el documento en el listado de archivos debajo del nombre del profesional. (Ante error de selección de archivo, se debe hacer clic en “Cancelar” y volver a comenzar)
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/cd8949ab-43fc-4d6f-b295-2fa1e7d088d2" width="60%" alt="Descripción de la imagen">
</p>
7. Campo de evolución: se habilita un campo de texto para ingresar la evolución de la atención realizada a la teleconsulta. Al finalizar la videollamada esta información migrará de forma automática a la HCE del paciente.
8. En la sección inferior de la pantalla se disponen diferentes botones para habilitar y deshabilitar la cámara y el micrófono, la funcionalidad de Chat y el botón para finalizar la teleconsulta.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/826649a4-3fd5-46b6-9205-ac6430f93cfd" width="33%" alt="Descripción de la imagen">
</p>
9. Funcionalidad de Chat: Al seleccionar el ícono de chat se habilita una ventana para intercambiar mensajes con el paciente.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/594932ac-4de7-4790-a292-a7f823f4eded" width="50%" alt="Descripción de la imagen">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/092456c9-07c8-41dc-8509-1efebe73d985" width="33%" alt="Descripción de la imagen">
</p>
10. Una vez finalizada la teleconsulta, se debe seleccionar el botón de finalizar la videollamada. Finalmente, después de haber completado la evolución, hacer clic en el botón "Concluir la visita de Telesalud”.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/092456c9-07c8-41dc-8509-1efebe73d985" width="33%" alt="Descripción de la imagen">
</p>
11. Al acceder a la Historia Clínica del paciente, se habrá generado un encuentro de Teleconsulta en el cual habrán migrado los registros realizados en la Plataforma donde se realizó la videollamada.
<p align="center">
<img src="https://github.com/ciips-code/aiotp/assets/94637812/966d0e6a-56eb-46cd-a9d4-e043eb9a1f0d" width="50%" alt="Descripción de la imagen">
</p>
