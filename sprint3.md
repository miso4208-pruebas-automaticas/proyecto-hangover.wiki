### Arquitectura Sprint 3

Para este sprint se tienen las siguientes modificaciones a nivel de arquitectura:
* Se define dividir el worker de acuerdo al tipo de pruebas, esto teniendo en cuenta el tema de concurrencia y el manejo de las colas.
* Se decide crear un modelo de base de datos Relacional en MySql, alojado en el RDS de amazon, que permite tener escalabilidad.
* Los reportes se basaran en la información que sea alojada a nivel de la base de datos, donde se tendra en cuenta el código de la ejecución de pruebas y el resultado, asi como el estado del mismo, para la vista.
* Se define que los reportes generados por las pruebas no quedaran en un archivo plano si no que estos podran ser visualizados desde el frontend de la aplicación. 

### Estrategia de pruebas

## Habitica Web

## 1. Estrategia de pruebas
### 1.1 Descripción de la aplicación

Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. A nivel de arquitectura es cliente servidor, trabaja con NODE 10, express y NPM 6. El front esta construido en VUE.  

### 1.2 Contexto de ejecución del proceso de pruebas
Las horas que invertiremos para la ejecución del plan de pruebas es 20 horas semanales por desarrollador, se cuenta con un equipo de cuatro ingenieros, que distribuirán su capacidad entre las aplicaciones que serán probadas.
A nivel de infraestructura contamos con cuentas de AWS con créditos educativos, en caso que se requiera, y maquinas locales propias para realizar las pruebas sobre la aplicación.


### 1.3 Objetivos del proceso de pruebas

Para esta iteración nos enfocamos en el CRUD de habitos, los puntos que se abordaron fueron:

* Realizar pruebas cypress y cucumber sobre la función de crear habitos. 
* Realizar pruebas cypress y cucumber sobre la función de cumplir la tarea.
* Realizar pruebas cypress y cucumber sobre la función de no cumplir la tarea. 
* Realizar pruebas cypress y cucumber sobre la función de editar la tarea.
 
### 1.4 Funcionalidades a probar
* Autenticación
* Administración de hábitos: Registro, eliminar, editar

### 1.5  Tipos y niveles de pruebas.
Pruebas E2E:
Se implementan scripts E2E para hacer pruebas de flujo completo sobre las funcionalidades referentes a la creación, edición y eliminación de habitos

## Habitica Mobile
## Calendula Mobile

### Repositorios

