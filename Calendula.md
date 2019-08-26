### 1. Estrategia de pruebas
### 1.1 Descripción de la aplicación

Calendula Es una aplicación desarrollada por el Centro Singular de investigación en Tecnologías de la información de la universidad de Santiago de Compostela, funciona como recordatorio para el seguimiento de toma de medicamentos, ademas de generar el recordatorio, el valor agregado que tiene es la posibilidad de crear rutinas y crear descansos o excepcion a ciertas fechas, siendo una aplicación configurable a la medida.
Calendula permite agrupar automáticamente si se cruzan alarmas en una sola, identificando al usuario todos los medicamentos que debe ingerir.

### 1.2 Contexto de ejecución del proceso de pruebas
Para esta fase de exploración de pruebas se cuenta con 4 Ingenieros y 12 horas semanales cada uno, los recursos a nivel de equipos son a nivel general celulares Android, con 4 GB de RAM conectados a red 4G. Cabe anotar que se usaran equipos Android que soportan como mínimo Android ver. 4.1 y Jelly Bean (API level 16).

### 1.3 Objetivos del proceso de pruebas
* Entender el funcionamiento y servicios de la aplicación.
* Identificar los puntos sensibles en sus funcionalidades.
* Conocer la aplicación.

### 1.4 Funcionalidades a probar
Las funcionalidades que se identificaron fueron:
* Registro de pacientes. 
* Autenticación
* Administración tareas y hábitos.
* Registro de medicamentos. 
* Alertas.

La aplicación permite el registro de varias personas, es decir llevar la rutina de medicamentos de varios pacientes.
La aplicación no cuenta con modulo de autenticación, ni registro.|
## 2. Funcionalidades que hacen parte del Core y deben ser probadas
| Funcionalidades |
| --- |
| Registro de medicamentos
Alertas
Listar rutinas| 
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
* Registro de paciente
* Registro de medicamentos
* Recordatorio
* Notificaciones simultaneas

### 3.5  Tipos y niveles de pruebas.
* Nivel:  Aceptación, Pruebas de caja negra: Para conocer funcionalidades, entender integraciones.

## 4. Arquitectura propuesta

Inicialmente definimos usar APPIUM, ya que ofrece la posibilidad de realizar pruebas E2E , esta herramienta esta basada en Selenium.