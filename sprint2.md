## Arquitectura V 2.0

Se redefine a nivel de componentes contar con dos Worker uno para Android y uno para web, contar con un dispatcher el cual se comunicara directamente con la aplicación construida en Angular. En cuanto a la infraestructura el despliegue se realizara localmente como una aplicación de escritorio, donde el usuario seleccionara la aplicación a probar, el tipo de prueba, y en caso de random la cantidad de pruebas que ejecutara. En cuanto a los reportes se generara un archivo en una ruta especifica, con el resultado de la ejecución, para Random testing se dejara explicito la semilla con la que se obtuvo el resultado.

## Resultado ejecucion:
Semilla: seed=1569294875580 count=20
|-----------|
   bash arg: -p
  bash arg: es.usc.citius.servando.calendula
  bash arg: -v
  bash arg: 20
:Monkey:** seed=1569294875580 count=20**
:AllowPackage: es.usc.citius.servando.calendula
:IncludeCategory: android.intent.category.LAUNCHER
:IncludeCategory: android.intent.category.MONKEY
// Event percentages:
//   0: 15.0%
//   1: 10.0%
//   2: 2.0%
//   3: 15.0%
//   4: -0.0%
//   5: -0.0%
//   6: 25.0%
//   7: 15.0%
//   8: 2.0%
//   9: 2.0%
//   10: 1.0%
//   11: 13.0%
:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=es.usc.citius.servando.calendula/.activities.StartActivity;end
    // Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=es.usc.citius.servando.calendula/.activities.StartActivity } in package es.usc.citius.servando.calendula
:Sending Trackball (ACTION_MOVE): 0:(4.0,-5.0) | 

## Repositorios:

| Tipo | Repositorio |
|------|-------------|
| Worker web | [https://github.com/miso4208-pruebas-automaticas/workerCucumber](worker-web) |
| Worker Android | [https://github.com/miso4208-pruebas-automaticas/Android_worker](worker-android) |
| Dispatcher | [https://github.com/miso4208-pruebas-automaticas/dispatcher](dispatcher) |
| Frontend | [https://github.com/miso4208-pruebas-automaticas/hangover-front](front) |

## Endpoints worker:

[Android](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/wiki/Worker-Android)
[ Web](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/wiki/Worker-Cypress)

## Ejecución proyecto:

**Random Testing ADB Monkey y Calabash:**

![android](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/demos/Sep-20-2019%2021-54-30.gif)


**Cypress:**

Se implementa un worker para realizar las pruebas sobre la aplicación habitica Web

El video de la ejecución de pruebas se encuentra en el siguiente link

[Pruebas cypress habitica Web](https://youtu.be/r5XqZv3Vvh4)
