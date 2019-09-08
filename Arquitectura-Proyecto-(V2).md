## Diagrama infraestructura

![Arquitectura de infraestructura](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/ArquitecturaApp3.png)

| Elemento | Responsabilidades |
| --- | --- |
|Usuario | Usuario que va elegir las aplicaciones a probar y el tipo de pruebas que se van a realizar sobre las mismas|
|WebServer | Se trata de una Instancia EC2 desplegada en AWS que se encarga de interactuar con el usuario, ahí se puede escoger la aplicación y que tipo de pruebas se van a realizar |
|Base de datos | Es una base de datos no relacional DynamoDB que permite guardar las parametrizaciones de las apps y de los tipos de pruebas a realizar sobre ellas|
|SQS Cola de procesos | Se encarga de recibir las ordenes de los procesos a ejecutar provenientes del WebServer|
|WorkerServer | Se encarga de recibir las ordenes de los procesos a ejecutar provenientes de la SQS y levantar el worker indicado para realizar el proceso|
|Workers | Instancias EC2 desplegadas en AWS que se encargan de ejecutar el proceso de pruebas del frameWork especifico que se requiere probar |
|S3| Sistema de almacenamiento que se utilizara para guardar los reportes de los resultados generados por los procesos de pruebas|

## Aplicación Front

### Diagrama de componentes

Esta vista permite aclarar los componentes que soportaran las diferentes funcionalidades ofrecidas por el sistema de pruebas en su parte Front.

![front](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/front.png) 

| Elemento | Responsabilidades |
| --- | --- |
|Modulo principal | Es el modulo que contiene todos los modulos de la aplicación y donde se realiza la configuración trasversal del sistema. |
|Modulo de seguridad | Este modulo se encarga de administrar los usuarios y perfiles (CRUD), y realizar la autenticación dentro del sistema. |
|Módulo de parametrización | Este modulo se encarga de parametrizar las aplicaciones (CRUD), tambien se encarga de definir para cada aplicación la estrategia de pruebas. |
|Módulo de ejecución | Este modulo se encarga de ejecutar las pruebas seleccionadas por el usuario, donde basado en la estrategia, se ejecutan las pruebas para una aplicación seleccionada |
|Módulo de reportes | Se encarga de obtener los resultados de la ejecución de cada una de las pruebas y exponerlos a la interfaz grafica para ser presentados a los usuarios. |
|Servicios de integración | Son los servicios que se encargan de comunicarse con el back a travez de servicios web REST |
|Back | Hace referencia a la aplicación back donde se ejecutan los workers los cuales tiene definidas la estrategias de cada tipo de prueba  |
