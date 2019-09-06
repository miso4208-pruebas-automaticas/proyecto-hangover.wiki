## Diagrama infraestructura

**//TODO** agregar y explicar diagrama de aws

## Aplicación Front

### Diagrama de componentes

Esta vista permite aclarar los componentes que soportaran las diferentes funcionalidades ofrecidas por el sistema de pruebas en su parte Front.

![front](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/front.png)# 

| Elemento | Responsabilidades |
| --- | --- |
|Modulo principal | Es el modulo que contiene todos los modulos de la aplicación y donde se realiza la configuración trasversal del sistema. |
|Modulo de seguridad | Este modulo se encarga de administrar los usuarios y perfiles (CRUD), y realizar la autenticación dentro del sistema. |
|Módulo de parametrización | Este modulo se encarga de parametrizar las aplicaciones (CRUD), tambien se encarga de definir para cada aplicación la estrategia de pruebas. |
|Módulo de ejecución | Este modulo se encarga de ejecutar las pruebas seleccionadas por el usuario, donde basado en la estrategia, se ejecutan las pruebas para una aplicación seleccionada |
|Módulo de reportes | Se encarga de obtener los resultados de la ejecución de cada una de las pruebas y exponerlos a la interfaz grafica para ser presentados a los usuarios. |
|Servicios de integración | Son los servicios que se encargan de comunicarse con el back a travez de servicios web REST |
|Back | Hace referencia a la aplicación back donde se ejecutan los workers los cuales tiene definidas la estrategias de cada tipo de prueba  |
