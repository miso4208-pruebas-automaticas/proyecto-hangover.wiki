## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/habitica.git
## 1. Explicación General de la Aplicación
| Descripción |
| --- |
| Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles.
Al registrar las tareas las convierte en un desafío donde las personas van ganando poderes por cumplir con sus tareas.
La interacción es generada por medio de un avatar, que es privado, es decir otro usuario no tiene acceso a este.
Existen desafíos y manejo de niveles a medida que se van superando tareas, haciendo que la interacción con la aplicación sea interesante y retadora. Al ser un juego de productividad permite el registro del avance diario, permitiendo su seguimiento en la aplicación web o móvil. |

## 2. Funcionalidades que hacen parte del Core y deben ser probadas
| Funcionalidades |
| --- |
| Registro en la aplicación autenticación
Creación de avatar.
Registro CRUD de tareas (hábitos buenos y malos)| 
Adicionar reconocimientos
## 3. Estrategia de pruebas
### 3.1 Descripción de la aplicación

Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. A nivel de arquitectura es cliente servidor, trabaja con NODE 10, express y NPM 6. El front esta construido en VUE.  

### 3.2 Contexto de ejecución del proceso de pruebas
Las horas que invertiremos para la ejecución del plan de pruebas es 20 horas semanales por desarrollador, se cuenta con un equipo de cuatro ingenieros, que distribuirán su capacidad entre las aplicaciones que serán probadas.
A nivel de infraestructura contamos con cuentas de AWS con créditos educativos, en caso que se requiera, y maquinas virtuales en la universidad (No se ha definido especificaciones).


### 3.3 Objetivos del proceso de pruebas

Inicialmente se busca:
* Tener una aproximación funcional con la aplicación conociendo su uso e integración. 
* Conocer la interfaz gráfica, identificando sus principales vulnerabilidades para dar un enfoque al plan de pruebas.
* Realizar un proceso completo donde se validen las principales funcionalidades de la aplicación.
 
### 3.4 Funcionalidades a probar
* Autenticación
* Registro de usuarios
* Administración de tareas: Registro, eliminar, editar
* Administración de hábitos: Registro, eliminar, editar

### 3.5  Tipos y niveles de pruebas.
Se realizaran pruebas de integración y aceptación, estas ultimas teniendo en cuenta que para esta fase del proyecto realizaremos una aproximación a la aplicación y su uso, el tipo es caja negra ya que se verificara el cumplimiento de requisitos funcionales, sin adentrar en la construcción y ejecución del código.

## 4. Arquitectura propuesta

Para las pruebas iniciales de aproximación tenemos planteado usar CasperJS, por la facilidad para su uso, ademas por la exploración que se puede realizar a la aplicación.