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