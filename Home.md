**NOMAD**

_Nomad es una app enfocada en la gestión y puesta en disposición de propiedades para alquileres temporales. Cuenta con una interfaz muy intuitiva y fácil de usar logrando así, experiencia de usuario agradable. Una vez logueado, puedes interactuar con la app administrando tus propiedades para ofrecerlas en alquiler como así también alquilar alguna de las que están disponibles.
Cuenta con validación de email y seguridad por token en cada sesión iniciada. También dispone de un sistema de filtrado de características para mejorar las búsquedas.
En el panel de control del usuario cuenta con el apartado de Mis Reservas donde vas a ver todas reservas del usuario y el apartado de Mis propiedades para la gestión de propiedades en alquiler.
Para lograr el funcionamiento se usaron distintas tecnologías que se verán en mas detalle mas adelante._

> Objetivos generales: 
Como objetivo de equipo se decidió implementar una filosofía de trabajo y compromiso muy grandes para lograr trabajar de una manera efectiva y que nos deje un aprendizaje y experiencia que nos sirva como base para el futuro. Partiendo de estos conceptos se pudo crear una app muy robusta, usando muchas tecnologías diversas y dándole muchas funcionalidades.

**Equipo**
- [***Ignacio Mosca***](https://www.linkedin.com/in/ignaciofmosca)

Antes de comenzar la carrera nunca había estudiado nada relacionado a la programación en una institución oficial, porque en mi secundaria tuve la modalidad de bachillerato en comunicación. A partir de los 16 años aproximadamente empecé a interesarme en todo este mundo y me fascinó la cantidad de aplicaciones que tenía en tan diferentes ámbitos.
Desde que me adentré en ese momento, pasé por muchas posibles aplicaciones. Al principió me interesé en el desarrollo de vídeo juegos y pude crear uno muy básico en Unity junto a un amigo de secundaria.
Luego de esa etapa, busqué obtener una mayor visión sobre el uso de los diferentes lenguajes y autodidácticamente me puse a desarrollar en lenguajes como C++ o C#, hasta llegar a Python, sobre el cual enfoqué la mayor cantidad de mi tiempo, debido a que hasta el día de hoy me llama mucho la atención todo lo que sea aplicable a inteligencia artificial y machine learning (incluso estuve utilizando una Raspberry PI para hacer conexiones con una placa de pruebas y para usar algunos componentes electrónicos simples).
Pasados algunos meses después de mis estudios en Python y haber ya empezado a crear paginas en HTML y CSS, ingresé en la carrera de CTD, que aunque nunca había utilizado realmente las principales tecnologías de la cursada, quería un reto que me incentive a mejorar tanto profesionalmente como socialmente.

**Bitácora del proyecto**
- Sprint 1
    - Roles desempeñados:
        - Infraestructura
        - Backend y BBDD
    - Tareas realizadas: 
        - Diseño de la red tanto gráficamente, como en AWS CloudFormation Designer
        - Creación de la API y algunos endpoints

- Sprint 2
    - Roles desempeñados:
        - Infraestructura
        - Backend y BBDD
    - Tareas realizadas:
        - Creación de la Infraestructura en AWS (Con Terraform)
        - Creación de los Pipelines para CI/CD
        - Creación y mapeo de la tabla imágenes en la BBDD y sus relaciones.

- Sprint 3
    - Roles desempeñados:
        - Infraestructura
        - Backend y BBDD
    - Tareas realizadas:
        - Creación del endpoint de reservas.
        - Con la ayuda de Patricio Alloco hicimos la seguridad y el flujo de usuarios en el backend.
        - Manejo de errores de usuarios en el backend para facilitar su visualización en el frontend.
        - El deploy ya estaba hecho con todos sus pipelines por este sprint, por lo que dockericé tanto los servidores en AWS, como los builds que se utilizaban en los pipelines.
        - Creación e implementación de un dominio con su certificado SSL correspondiente tanto en el frontend como en el backend.
        - Mail personalizado para enviar los correos necesarios a los usuarios registrados y mejorar su experiencia con nuestro producto.

- Sprint 4
    - Roles desempeñados:
        - Infraestructura
        - Backend y BBDD
    - Tareas realizadas:
        - Implementación de terraform en los pipelines junto a un estado remoto del mismo para la automatización completa final de todos los componentes de la infraestructura.
        - Manejo de errores en los productos y las reservas del backend para facilitar su visualización en el frontend.
        - Gracias a los métodos de Tomás Bernardin para crear productos en la BBDD y en el Bucket S3 desde el backend, creé la actualización de un producto con su manejo de errores correspondiente.

**Fortalezas**

| Tecnología| Fortaleza|
| ------ | ------ |
| Front end| :large_blue_circle: :white_circle: :white_circle: |
| Back end| :large_blue_circle: :large_blue_circle: :large_blue_circle:|
| Infraestructura| :large_blue_circle: :large_blue_circle: :large_blue_circle:|
| Testing / QA| :large_blue_circle: :large_blue_circle: :white_circle:|
| Base de datos| :large_blue_circle: :large_blue_circle: :white_circle:|


- [***Tomas Bernardin***](https://www.linkedin.com/in/tomasbernardin/)

Personalmente mi formación académica en el secundario estuvo orientada a la economía, realizando un bachillerato en gestión y administración de las organizaciones. Luego de indagar en distintas carreras, comencé a cursar Ingeniería Electrónica en la Universidad Tecnológica Nacional. En ella, curse materias relacionadas a la programación, principalmente orientadas a la utilización del lenguaje C. Esta materia en particular me incentivó a continuar en el desarrollo de mis habilidades en la programación.
Previamente a la carrera de CTD, realice un curso de Formación Profesional de Desarrollo de Sitios Web en la DaVinci, la cual siento que no me aporto demasiado. Seguí investigando hasta que me encontré con el programa de Digital House que consideré que estaba mas orientado a lo que yo estaba buscando para mi futuro profesional. 

**Bitácora del proyecto**
- Sprint 1
    - Roles desempeñados:
        - Backend y BBDD
        - Frontend
    - Tareas realizadas: 
        - Participación en el armado del DER
        - Creación de la API y algunos endpoints
        - Funcionamiento y validaciones del Login y Alta de usuarios desde el Frontend.
        - Implementación de Log4J para loguear los eventos de la API.

- Sprint 2
    - Roles desempeñados:
        - Backend y BBDD
    - Tareas realizadas:
        - Creación de los endpoints solicitados en el sprint.
        - Creación y mapeo en BBDD y sus relaciones.
        - Utilización de postman para testear el funcionamiento de la API.
        - Implementación de Swagger para documentar la API.

- Sprint 3
    - Roles desempeñados:
        - Backend y BBDD
    - Tareas realizadas:
        - Creación de los endpoints solicitados en el sprint.
        - Creación de un filtro personalizable y escalable para la búsqueda de productos en la base de datos.
        - Utilización de postman para testear el funcionamiento de la API.

- Sprint 4
    - Roles desempeñados:
        - Backend y BBDD
    - Tareas realizadas:
        - Creación de los endpoints solicitados en el sprint.
        - Conexión del Bucket S3 de AWS con el endpoint de Imágenes para poder cargar imágenes en los productos a la hora de crear o modificar los mismos.
        - Utilización de postman para testear el funcionamiento de la API.

**Fortalezas**

| Tecnología| Fortaleza|
| ------ | ------ |
| Front end| :large_blue_circle: | :white_circle: :white_circle: |
| Back end| :large_blue_circle: :large_blue_circle: :large_blue_circle:|
| Infraestructura| :large_blue_circle: :large_blue_circle: | :white_circle:|
| Testing / QA| :large_blue_circle: | :white_circle: :white_circle:|
| Base de datos| :large_blue_circle: :large_blue_circle: :large_blue_circle:|

- [***Francisco Alamino***](https://www.linkedin.com/in/francisco-alamino/)
- [***Patricio Alloco***](https://www.linkedin.com/in/patricio-oscar-alloco-b87659218/)

Inicie la carrera de Digital House en Febrero de 2022, previamente contaba con algunos conocimientos de programación porque realice los cursos de programador Full 
Stack de Egg Educación y las dos etapas de Argentina Programa dictados por la Nación. Entre en la carrera con el objetivo de afianzar mis conocimientos y capacitarme para trabajar en el mundo de sistemas. Me interesa mucho la parte de backend y el lenguaje en el que mas cómodo me siento es en Java.

- Sprint 1
    - Roles desempeñados:
        - Backend y BBDD
        - Testing
    - Tareas realizadas:
        - Armado de mapa de relaciones de entidades.
        - Distribución de proyecto y armado de entidades.
        - Test unitarios.
        - Creación de batería de testing y testeo de la aplicación.

- Sprint 2
    - Roles desempeñados:
        - Backend y BBDD
        - Testing
    - Tareas realizadas:
        - Complementación de entidades y métodos.
        - Creación de endpionts de busqueda para servir al front.
        - Test unitarios.
        - Testeo de la aplicación.

- Sprint 3
    - Roles desempeñados:
        - Backend y BBDD
        - Testing
    - Tareas realizadas:
        - Armado de seguridad con JWT y password encoder para la app junto a Ignacio Mosca.
        - Armado de metodos para chequeo de usuario logueado.
        - Test unitarios.
        - Testeo de la aplicación.

- Sprint 4
    - Roles desempeñados:
        - Backend y BBDD
        - Testing
    - Tareas realizadas:
        - Re estructuración de entidades y creación de métodos de policy para servir al front con mejor performance.
        - Test unitarios.
        - Reporte final de testing.
        - Testeo de la aplicación.

**Fortalezas**

| Tecnología| Fortaleza|
| ------ | ------ |
| Front end| :large_blue_circle: :white_circle: :white_circle: |
| Back end| :large_blue_circle: :large_blue_circle: :large_blue_circle:|
| Infraestructura| :large_blue_circle: :white_circle: :white_circle:|
| Testing / QA| :large_blue_circle: :large_blue_circle: :large_blue_circle:|
| Base de datos| :large_blue_circle: :large_blue_circle: :large_blue_circle:|


> Metodología de trabajo: Como metodología principal de trabajo se utilizo Scrum, donde nos permitió poder organizarnos con las tareas a desarrollar y división de las mismas. Al mismo tiempo siempre estábamos informados y actualizados con los avances del proyecto y agilizo mucho la comunicación entre los integrantes del equipo.
Para la asignación de tareas fuimos debatiendo cada una de ellas en grupo y asignando las mismas de acuerdo a las capacidades mas fuertes de los integrantes del equipo. 
Previo a la asignación de tareas se organizo nuestro controlador de versiones en distintas ramas para tener en producción una versión estable y poder trabajar de forma segura en las otras ramas de desarrollo.

**Bitácora del proyecto**

- Sprint 1

El comienzo del proyecto fue de mucho debate y organización en los primeros días. Se armo el proyecto tanto el fornt en React como el back en Springboot. Se organizo el diagrama de clases, las entidades obligatorias y las que creíamos que íbamos a utilizar a lo largo del proyecto. Se desarrollaron muchas vistas y un diseño acorde a la visión que teníamos para el proyecto terminado. En cuanto a la infraestructura se fue diseñando una estructura ideal para poder poner en producción una aplicación estable y performante. 
También se planifico una estrategia de testing que se siguió a lo largo de todo el proyecto. 
El equipo de trabajo en esta etapa se comporto de forma muy profesional y fue capaz de realizar todas las tareas a parte de la organización y la visión conjunta de lo que se quería llevar a cabo.


- Sprint 2

Esta fue una etapa de funcionalidades. Se hizo mucho énfasis en poder servir a la app con las funcionalidades que se pedían y al mismo tiempo armar bien una base de datos con muchas mas entidades y relaciones entre cada una de las clases. A nivel estético la app siguió mejorando, armando filtros, calendarios funcionales y distintas vistas de productos.
En cuanto a la infraestructura se logro poner en producción la primer versión del proyecto con pipelines automáticos que subían los cambios con cada commit que se realizaba. Esto fue un gran avance para el proyecto que nos dio la tranquilidad de que todo estaba funcionando bien y cumplíamos con los requisitos y mas.


- Sprint 3 

En el sprint de la seguridad el equipo se lució. Se pudo agregar con mucho éxito varias capas de seguridad, desde validaciones de campos en los formularios hasta la verificación de correo electrónico y token de seguridad para cada sesión de usuarios. Se crearon funcionalidades para reservas de productos y filtros especiales para búsqueda especifica cumpliendo con los requisitos y varias opciones de búsqueda extras.
Para la infraestructura y haciéndole honor al sprint se agrego un dominio propio y el mismo se habilito con seguridad. Acá se cambio la estrategia y se corrió el pipeline para que actualice los cambios pero no se suban a producción hasta que no tengamos la siguiente versión del proyecto estable. También se sumo la dockerización de todo el proyecto.
Párrafo a parte para la visual del proyecto, se creo la sección de reservas totalmente funcional junto con el apartado de Mis reservas y se mejoro de forma notable la experiencia de usuario.


- Sprint 4

En esta etapa se tomo la decisión de un cambio en los roles que se pretenden para al aplicación otorgándole la posibilidad a que cada usuario pueda alquilar propiedades como así también poner en alquiler alguna propiedad, armado un apartado para la gestión de productos. Se trabajo mucho a nivel del back para poder servir con todas las necesidades y ni hablar de parte del front que se creo todo un apartado de gestión que esta a la altura del proyecto. Para esta parte y como en cada sprint la estrategia de testing se fue cumpliendo con distintas sesiones y se fueron corrigiendo los distintos inconvenientes.

Como conclusión general durante todo el proyecto se fueron aplicando distintas estrategias y tecnologías necesarias para cumplir con los objetivos. Se trabajo muy bien de forma individual pero sobre todo en equipo cuando las cosas se tornaban difíciles. Se aprendió mucho en el camino y podemos decir que de a poco nos vamos transformando en profesionales. 

**Tecnologías utilizadas**


- Gestión de proyecto
    - Gitlab

- Desarrollo del proyecto
    - Front end
        - Visual Studio Code
        - React
        - Vite
    - Back end
        - InteliJ
        - Springboot
        - Maven
        - Java 18
        - JWT
        - Sring Security
        - Lombok
        - AWS client
        - Modelmapper
    - Base de datos
        - Workbench
        - JDBC
        - MySql connector
    - Testing   
        - Junit
        - Postman
        - Selenuim
    - Infraestructura
        - Docker
        - AWS service
        - Terraform
        - Gitlab

**Documentación técnica del proyecto**

Para levantar el proyecto se recomienda clonar el repositorio desde Gitlab y pararse en la rama develop para la producción. A nivel de front, abrir el preyecto con Visula Studio Code e instalar las dependencias de node y luego levantar con el comando npm run dev. 
Para el back se recomienda abrir y correr el proyecto en IntelliJ. El mismo esta organizado en las carpetas configurations, controller, customFilters, dto, entities, exception, repository, security, service y utils. Además un apartado para los test unitarios. 
Para la base de datos se armo la estructura en un mapa de relaciones y se creo gracias a jdbc y el mysql connector.

![image](uploads/90869fd8827b67ffcf56be9f49f3573a/image.png)

**Infraestructura**

**Grafico de la Infraestructura actual:**
![Infraestructura Actual](https://s3-0222ftc1-grupo2-backend.s3.us-east-2.amazonaws.com/infra-images/Infra+Actual.jpeg)

**Grafico de la Infraestructura deseada:**
![Infraestructura Deseada](https://s3-0222ftc1-grupo2-backend.s3.us-east-2.amazonaws.com/infra-images/Infra+Deseada.jpeg)

Aunque la infraestructura está automatizada, es necesario tener variables preestablecidas de antemano para poder ejecutarla correctamente en diferentes entornos.

**Los requisitos obligatorios son:**

- AWS:
    - Tener una cuenta de AWS con acceso a las credenciales necesarias para el inicio de sesión con IAM.
    - Contar con los servicios de AWS EC2, S3 Bucket y un endpoint a una base de datos remota.
    - Contar con llaves privadas para la conexión SHH con las instancias EC2.

- Google:

    - Contar con un Gmail y sus credenciales (en nuestro caso es personalizado gracias a Google Workspace) para el envío de los mails necesarios a los usuarios registrados.
    - En caso de utilizar un mail personalizado en Google Workspace, verificar la titularidad del dominio siguiendo los pasos recomendados por este servicio.
    - Contar con una cuenta de prueba de Google Cloud, habilitar la API de Cloud DNS y crear las credenciales necesarias para el inicio de sesión con software de terceros.

- Dominio:

    - Contar con un dominio personalizado y conectarlo a los servidores de Google Cloud DNS (esta conexión varía según qué empresa estás utilizando para crear tu dominio).

- Docker:

    - Contar con una cuenta gratuita de Docker Hub y crear las credenciales necesarias para el inicio de sesión en softwares de terceros.

- Gitlab:

    - Contar con un token de registro de runners para poder utilizarlos correctamente al momento de dockerizar las instancias dentro de los EC2.
    - Para la correcta ejecución del pipeline de deploy, es necesario hacer un merge desde la rama Develop hacia la rama Main.

**Variables a configurar en Gitlab CI/CD:**

- AWS_TERRAFORM_CREDENTIALS:
    - Credenciales brindadas al provider de Terraform de la cuenta IAM de AWS a utilizar.

- BACKEND_SERVER_IP && FRONTEND_SERVER_IP
    - Ips privadas de las dos instancias de AWS, son utilizadas para hacer la conexión SSH desde los pipelines al gitlab runner.

- CI_PROJECT_PATH
    - Nombre completo de la ruta donde vamos a guardar las imágenes de Docker creadas. Ej: "nombredeusuario/proyectointegrador".

- CI_REGISTRY && CI_REGISTRY_USER && CI_REGISTRY_PASSWORD
    - Nombre del registro a utilizar ("docker.io") y credenciales para software de terceros de la cuenta de Docker creada.

- DOTENV_CONFIG_BACKEND
    - Configuración con datos sensibles para la instancia de Backend, esta variable es transformada en un archivo ".env" dentro de la carpeta "grupo2-backend/src/main/resources".

- GOOGLE_TERRAFORM_CREDENTIALS
    - Credenciales en formato JSON de la cuenta creada en Google Cloud.

- NEW_NGINX_CONF && SERVER_XML
    - Configuraciones necesarias para Nginx Y Apache Tomcat respectivamente. Estas variables se convertirán en archivos "nginx.conf" y "server.xml" para crear las imágenes de Docker y configurar las peticiones https una vez que sean desplegadas.

- SERVER_USER
    - Nombre del usuario dentro del sistema operativo en el cual nos conectaremos vía SSH.

- SSH_PRIVATE_KEY_BACKEND && SSH_PRIVATE_KEY_FRONTEND
    - Llaves privadas de las dos instancias de AWS para el Frontend y el Backend.

- TF_VAR_backend_instance_ip && TF_VAR_frontend_instance_ip
    - IP estática a crear del Backend Y Frontend en AWS desde Terraform.

- TF_VAR_gitlab_runner_token
    - Token de registro del Runner de Gitlab.

- TF_VAR_google_project_id
    - ID del proyecto de Google generado para las DNS.

- TF_VAR_main_vpc_cidr
    - CIDR a crear dentro de la VPC en AWS.

- TF_VAR_public_subnet_cidr
    - CIDR a crear dentro de la subnet pública en AWS.

**Extras:**

- En caso de querer modificar el entorno completamente, para crear desde cero la infraestructura, es necesario modificar las variables públicas dentro de los módulos de la rama de Terraform para que apunten correctamente a los nuevos valores establecidos.

- También es necesario modificar los archivos de Docker Compose creados para las dos instancias haciendo que apunten correctamente a la imagen deseada.

- Los pipelines actuales crean las versiones empaquetadas del Frontend y el Backend según las rutas relativas a nuestro repositorio. En caso de querer modificarlas, es necesario cambiarlas dentro del pipeline de la rama Main y dentro de los Dockerfiles correspondientes.

- En caso de querer destruir completamente la infraestructura, descomentar el apartado destroy en el terraform-pipeline y ejecutarlo. Una vez llegado al job de destrucción es necesario darle permiso de ejecución manualmente.

**Testing**

Para las evaluaciones de testing se utilizaron distintas técnicas y herramientas que se fueron aplicando en cada sprint. 
Se realizaron casos de prueba, test exploratorios, test de regresión, test no funcionales, pegadas a la API con Postman, test automáticos con Selenium IDE y además test unitarios en el back del proyecto con Mokito.
Los casos de fallo o error fueron detallados en una planilla y se repitieron tests hasta solucionar los problemas.
Como estrategia de equipo se decidió que cada desarrollador comprobara y testeara el funcionamiento de la issue que se le asignó antes de subir sus cambios, permitiendo así reducir la cantidad de sesiones de testing a implementar. Además a la finalización del sprint ya con el MVP terminado y previo a subir a producción se corrió una batería de testing garantizando así el correcto funcionamiento de la versión.