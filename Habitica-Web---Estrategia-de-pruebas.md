## 1. Estrategia de pruebas
### 1.1 Descripción de la aplicación

Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. A nivel de arquitectura es cliente servidor, trabaja con NODE 10, express y NPM 6. El front esta construido en VUE.  

### 1.2 Contexto de ejecución del proceso de pruebas
Las horas que invertiremos para la ejecución del plan de pruebas es 20 horas semanales por desarrollador, se cuenta con un equipo de cuatro ingenieros, que distribuirán su capacidad entre las aplicaciones que serán probadas.
A nivel de infraestructura contamos con cuentas de AWS con créditos educativos, en caso que se requiera, y maquinas virtuales en la universidad (No se ha definido especificaciones).


### 1.3 Objetivos del proceso de pruebas

En la semana anterior se realizo una primera aproximación al proyecto de habitica web,
Entendiendo su funcionamiento e integración, conociendo su interfaz gráfica, los puntos que se abordaron fueron:

* Tener una aproximación funcional con la aplicación conociendo su uso e integración. 
* Conocer la interfaz gráfica, identificando sus principales vulnerabilidades para dar un enfoque al plan de pruebas.
* Realizar un proceso completo donde se validen las principales funcionalidades de la aplicación.
 
### 1.4 Funcionalidades a probar
* Autenticación
* Registro de usuarios
* Administración de tareas: Registro, eliminar, editar
* Administración de hábitos: Registro, eliminar, editar

### 1.5  Tipos y niveles de pruebas.
Pruebas de unidad:
En la revisión de los repositorios se encuentra ya definidas pruebas unitarias sobre: API, common y client. Ya con la definición existente de pruebas se define realizar prueba unitarias de autenticación, administración de tareas y habitos.

Pruebas de integración: 
Pruebas E2E: 
 * Record and replay: Para la grabación de estos escenarios se define realizarlos con SELENIUM.
 * API: La programación de estas pruebas se realizara con Protractor.

![selenium](https://www.dataart.com.ar/media/2894872/1.png)
          (Selenium, tomado DartArt)

Se realizaran pruebas de integración y aceptación, estas ultimas teniendo en cuenta que para esta fase del proyecto realizaremos una aproximación a la aplicación y su uso, el tipo es caja negra ya que se verificara el cumplimiento de requisitos funcionales, sin adentrar en la construcción y ejecución del código.