## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/habitica-android.git
## 1. Explicación General de la Aplicación

| Descripción |
| --- |
| Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles.
Al registrar las tareas las convierte en un desafio donde las personas van ganando poderes por cumplir con sus tareas.
La interacción es generada por medio de un avatar, que es privado, es decir otro usuario no tiene acceso a este.
Existen desafios y manejo de niveles a medida que se van superando tareas, haciendo que la interaccion con la aplicación sea interesante y retadora. Al ser un juego de productividad permite el registro del avance diario, permitiendo su seguimiento en la aplicacion web o movil. |
## 2. Funcionalidades que hacen parte del Core y deben ser probadas
| Funcionalidades |
| --- |
| Registro en la aplicacion autenticacion
Creacion de avatar.
Registro CRUD de tareas (habitos buenos y malos)
Adicionar reconocimientos
Programación de tareas
Gamification
Social
Shopify
Mensajes| 
## 3. Estrategia de pruebas
### 3.1 Descripción de la aplicación

Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. La arquitectura de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como manejador de paquetes y Android-tools. El proyecto cuenta con 67 contribuidores.

### 3.2 Contexto de ejecución del proceso de pruebas
Para esta fase de exploración de pruebas se cuenta con 4 Ingenieros y 12 horas semanales cada uno, los recursos a nivel de equipos son a nivel general celulares Android, con 4 GB de RAM conectados a red 4G.
### 3.3 Objetivos del proceso de pruebas
* Entender el funcionamiento y servicios de la aplicación.
* Identificar los puntos sensibles en sus funcionalidades.
* Conocer la aplicación.

### 3.4 Funcionalidades a probar
* Registro
* Autenticación
* Administración tareas y hábitos.
* Seguimiento del proceso.
* Alertas.

### 3.5  Tipos y niveles de pruebas.
Las pruebas que se realizaran son exploratorias, de nivel aceptación en condiciones reales  y celulares personales.

## 4. Arquitectura propuesta
En el microsprint 1 para pruebas E2E se usara ESPRESSO, que es un framework para pruebas de interfaz de usuarios en Android.

## 5. Flujo de pantallas

![FlujoHabiticaMovil](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/FlujoHabiticaMovil.jpg)