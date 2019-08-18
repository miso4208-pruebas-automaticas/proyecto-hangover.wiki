## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/habitica-android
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

Aplicación que funciona como recordatorio para el seguimiento de toma de medicamentos.

A nivel de arquitectura está construida en Kotlin versión 1.3.0, manejador de paquetes Gradle 3.2.1, integra pruebas unitarias con Mockito y usa android-tools. En su estructura principal cuenta con 15 paquetes y 
12 contribuidores y 28 releases.

### 3.2 Contexto de ejecución del proceso de pruebas

Esta primera fase cuenta con 4 ingenieros con 12 horas semanales cada uno, en un sprint de tres semanas. Las pruebas se realizaran en dispositivos Android en versión 9 (PIE, liberada en Agosto de 2018) y versión 8 de 2017, equipos personales, marcas Huawei, Samsung, Xiomi, de 4 GB de memoria RAM.

### 3.3 Objetivos del proceso de pruebas

* Exploración de funcionalidades
* Identificar posibles alarmas y servicios de la aplicación.

### 3.4 Funcionalidades a probar
* Autenticación
* Registro de usuarios
* Administración de tareas: Registro, eliminar, editar
* Administración de hábitos: Registro, eliminar, editar

### 3.5  Tipos y niveles de pruebas.
* Nivel:  Aceptación, Pruebas de caja negra: Para conocer funcionalidades, entender integraciones.

## 4. Arquitectura propuesta

Inicialmente definimos usar APPIUM, ya que ofrece la posibilidad de realizar pruebas E2E , esta herramienta esta basada en Selenium.