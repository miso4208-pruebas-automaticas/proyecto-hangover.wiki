## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/calendula.git

## 1. Estrategia de pruebas
### 1.1 Descripción de la aplicación

Calendula Es una aplicación desarrollada por el Centro Singular de investigación en Tecnologías de la información de la universidad de Santiago de Compostela, funciona como recordatorio para el seguimiento de toma de medicamentos, ademas de generar el recordatorio, el valor agregado que tiene es la posibilidad de crear rutinas y crear descansos o excepcion a ciertas fechas, siendo una aplicación configurable a la medida.
Calendula permite agrupar automáticamente si se cruzan alarmas en una sola, identificando al usuario todos los medicamentos que debe ingerir.

### 1.2 Contexto de ejecución del proceso de pruebas
Para esta fase de exploración de pruebas se cuenta con 4 Ingenieros y 12 horas semanales cada uno, los recursos a nivel de equipos son a nivel general celulares Android, con 4 GB de RAM conectados a red 4G. Cabe anotar que se usaran equipos Android que soportan como mínimo Android ver. 4.1 y Jelly Bean (API level 16).

### 1.3 Objetivos del proceso de pruebas
* Entender el funcionamiento y servicios de la aplicación.
* Identificar los puntos sensibles en sus funcionalidades.
* Conocer a fondo la aplicación.

### 1.4 Funcionalidades a probar

Las funcionalidades que se identificaron fueron:
* Registro de pacientes. 
* Registro de Medicamentos.
* Rutina de Medicamentos.
* Pautas de usuario. 
* Alertas.

### 1.5 Tipos y niveles de pruebas.

Las pruebas iniciales que se realizaron fueron exploratorias, de nivel aceptación en condiciones reales y celulares personales, se uso android Huawei P20 lite, memoria de 32GB y 4GB de ram. Se realizara pruebas de caja blanca: unidad e integración para validar los componentes de la aplicación. Pruebas E2E con Espresso, teniendo en cuenta que está aplicación está desarrollada en Android. 