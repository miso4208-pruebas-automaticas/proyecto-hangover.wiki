## 1. Estrategia de pruebas
### 1.1 Descripción de la aplicación

Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. A nivel de arquitectura es cliente servidor, trabaja con NODE 10, express y NPM 6. El front esta construido en VUE.  

### 1.2 Contexto de ejecución del proceso de pruebas
Las horas que invertiremos para la ejecución del plan de pruebas es 8 horas semanales por desarrollador, se cuenta con un equipo de cuatro ingenieros, que distribuirán su capacidad entre las aplicaciones que serán probadas.
A nivel de infraestructura se realizaran las pruebas locales sin desplegar la aplicación en la nube


### 1.3 Objetivos del proceso de pruebas

Para esta iteración nos enfocamos en el registro de personas en Habitica web, y se realizaran las pruebas con datos aleatorios:

* Realizar pruebas cypress integrado con mockaro para la creación de un usuario. 
* Realizar pruebas cypress integrado con mockaro para validar el ingreso a la aplicación del usuario.
 
### 1.4 Funcionalidades a probar
* Registro

### 1.5  Tipos y niveles de pruebas.
Pruebas E2E:
Se implementan scripts E2E para hacer pruebas de flujo completo sobre las funcionalidades referentes a registro de nuevos usuarios, con el cambio de hacerse con datos aleatorios.

### 1.6 Generación de reportes

Cypress:

Se implementa el generador de reportes Mochawesome-report que permite generar reportes mas amigables para el usuario en un archivo HTML

Cucumber:

Se implementa el generador de reportes wdio-cucumberjs-json-reporter que permite generar reportes mas amigables para el usuario en un archivo json
