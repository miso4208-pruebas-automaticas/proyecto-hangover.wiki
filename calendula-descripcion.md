## Dirección del repositorio: 
https://github.com/miso4208-pruebas-automaticas/calendula.git
## 1. Explicación General de la Aplicación
### Descripción

Es una aplicación desarrollada por el Centro Singular de investigación en Tecnologías de la información de la universidad de Santiago de Compostela, funciona como recordatorio para el seguimiento de toma de medicamentos, ademas de generar el recordatorio, el valor agregado que tiene es la posibilidad de crear rutinas y crear descansos o excepciones a ciertas fechas y medicamentos.
Calendula permite agrupar automaticamente si se cruzan alarmas en una sola, identificando al usuario todos los medicamentos que debe ingerir.

La aplicación permite el registro de varias personas, es decir llevar la rutina de medicamentos de varios pacientes. Y es de destacar que no requiere autenticación, facilitando su uso.

Cuenta con las siguientes opciones:
* Botiquín:
Donde se puede tener el control de los medicamentos que se quieren manejar por paciente, se registran medicamentos accediendo a una base de datos con la que cuenta la aplicación.
* Rutinas:
Corresponden a hábitos del paciente como desayuno, cena, onces. Las rutinas cuando se cruzan la aplicación genera una única alerta. Por ejemplo "cada 2 días antes del almuerzo.."
* Pautas: Define la toma de medicamentos, cuenta con un editor de pautas. Estas pautas pueden ser: 
 * Vinculadas a rutinas.
 * Intervalo de horario.
 * Ciclo de tomas/descanso.

* Recordatorios: 
Genera las alertas para recordar la toma de medicamentos.

## Sobre la aplicación:

### Versión: 
Está aplicación para su correcto funcionamiento requiere minimo Android 4.1, Jelly Bean (API level 16).

### Seguridad:
En cuanto a la seguridad la aplicación no cuenta con autenticación, pero tiene una opción de privacidad, en está opción permite configurar un bloqueo para la app el cual es un PIN de 4 dígitos, indicando frecuencia de bloqueo y permitiendo habilitar el desbloqueo por huella.
Otra funcionalidad que tiene en cuanto a privacidad es la habilitación de ventana segura, lo que impide captura de pantallas.

![seguridad](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/privacidad.jpeg)

### Notificaciones
En cuanto a notificaciones la aplicación permite configurar el tono, si se quiere vibración y definir cada cuanto se quiere repetir la alarma. Otra notificación importante es en caso que se agoten los medicamentos en ciertos rangos de tiempo.

### Instalación:
Para la instalación se requiere tener el ANDROID SDK
Android SDK Build-Tools 27.0.3
Ademas usar gradle para el manejo de dependencias. El proyecto ya cuenta con un wrapper instalado version 4.6.

### Modulos

El repositorio cuenta con 16 paquetes, uno de utilidades en Klotin, gradle

![modulo](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/modulos.png)
 
### Test unitarios

El repositorio cuenta con test unitarios solo para 3 modulos.

![test](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/test.png)

## 2. Funcionalidades que hacen parte del Core y deben ser probadas
| Funcionalidades |
| --- |
| Botiquín -> Registro de medicamentos
Registro de pacientes
Alertas
Crear rutinas
Crear pautas| 

## 3. Estrategia de pruebas
3.1 Descripción de la aplicación
Aplicación que funciona como recordatorio para el seguimiento de toma de medicamentos. A nivel de arquitectura está construida en Kotlin versión 1.3.0, manejador de paquetes Gradle, wrapper 4.6, integra pruebas unitarias con Mockito y usa android-tools. En su estructura principal cuenta con 15 paquetes y 12 contribuidores y 28 releases.

3.2 Contexto de ejecución del proceso de pruebas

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

### Flujos:

## Inicial:
![inicial](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/inicial.png)

## Pacientes:

![paciente](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/personas.png)

## Diagrama secuencia: Pacientes:
![pacientes](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/calendula_flow.png)


## Botiquín:

![botiquin](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/medicamentos.png)

## Diagrama secuencia: Botiquín

![botiquin](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/botiquin.png)

## Rutinas:

![rutinas](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/rutinas.png)

## Diagrama secuencia: Rutinas

![rutinas](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/rutinas.png)

## Pautas:

![pautas](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/flujos/pautas.png)

## Diagrama secuencia: Pautas

![pautas](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/calendula/pautas.png)