## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/habitica-android.git
## 1. Explicación General de la Aplicación

| Descripción |
| --- |
| Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles.
Al registrar las tareas las convierte en un desafio donde las personas van ganando poderes por cumplir con sus tareas.
La interacción es generada por medio de un avatar, que es privado, es decir otro usuario no tiene acceso a este.
Existen desafios y manejo de niveles a medida que se van superando tareas, haciendo que la interaccion con la aplicación sea interesante y retadora. Al ser un juego de productividad permite el registro del avance diario, permitiendo su seguimiento en la aplicacion web o movil. |
## Sobre la aplicación:

### Versión: 
La ultima versión de la aplicación es 2.0.3 del 16 de Agosto de 2019, requiere android 5.0 o versiones posteriores

### Seguridad:
En cuanto a la seguridad la aplicación cuenta con autenticación por medio de usuario y contraseña, se integra con las API de Facebook y Google, cuenta con un API propio que permite interacturar con aplicaciones de terceros a través del No. de usuario y un Token

### Notificaciones
Permite personalizar la recepción de notificaciones con respecto a los mensajes privados, los desafios, las gemas, las invitaciones a las party, entre otras, así mismo, permite establecer un recordatorio diario para la realización de las tareas.

### Instalación:
Para la instalación se requiere tener el ANDROID SDK
Android SDK Build-Tools 27.0.3
Ademas usar gradle para el manejo de dependencias. El proyecto ya cuenta con un wrapper instalado version 5.6.

### Modulos

El repositorio cuenta con 17 paquetes, uno de utilidades en Klotin, gradle

![Modulos](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/ModulosHabitica.png) 

### Test unitarios

El repositorio cuenta con pruebas unitarias sobre el modulo API, los datos, algunos Helpers, entre otros haciendo uso de robolectric.

![TestsHabitica](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/TestsHabitica.png)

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
| Ingeniero | Tiempo dedicación Semanal |
| --- | --- |
| Adriana Bonilla | 4 |
| Alejandro Martinez | 4 |
| Alex Romero | 4 |
| Leonardo Valbuena | 4 |

Se cuenta con 4 ingenieros con 12 horas semanales cada uno, pero el tiempo que se estima para estas pruebas teniendo en cuenta la dedicación en las otras aplicaciones y otros trabajos de la materia es de 4 horas semanales. Las pruebas se realizaran en dispositivos Android en versión 9 (PIE, liberada en Agosto de 2018) y versión 8 de 2017, equipos personales, marcas Huawei, Samsung, Xiomi, de 4 GB de memoria RAM. En cuanto a computadores se cuenta con:

| Ingeniero | Especificación Equipo | Especificación celular |
| --- | --- | --- |
| Adriana Bonilla | Asus Core i7 2,8 ghz, 1 TB, 8 RAM | Huawei P9 PRO 4 GB RAM |
| Alejandro Martinez | Dell core i7 de 2,8 ghz y 16 gb de ram | Asus Zenfone 2 de 4 gb de ram |
| Alex Romero | msi ge72 apache pro i7 2.8 ghz 16gb de ram | Huawei P20 lite 4 gb de ram y 32 gb |
| Leonardo Valbuena | MacBook Pro core i7 16 ram | IPhone 7 32gb | 


## 4. Arquitectura propuesta
En el microsprint 1 para pruebas E2E se usara ESPRESSO, que es un framework para pruebas de interfaz de usuarios en Android.

## 5. Flujo de pantallas

![FlujoHabiticaMovil](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/FlujoHabiticaMovil.jpg)

## 6. Despliegue de aplicación en ambiente local

![DespliegueAndroidStudio](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/DespliegueHabiticaAndroid.png)