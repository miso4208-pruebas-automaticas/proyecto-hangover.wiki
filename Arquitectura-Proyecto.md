La aplicación debe ser sencilla de desplegar, por lo tanto optamos por utilizar los servicios en la nube de firebase ya que dentro de los atributos de calidad uno de los mas importantes en la mantenibilidad, ya que como es una aplicación de ejecución de pruebas automatizada debemos siempre estar ajustándola para probar diferentes aplicaciones y funcionalidades. 

Utilizando los servicios en la nube que ofrece firebase, nos ahorramos tiempo en temas de configuración de servidores y despliegue.

A continuación se ilustra una vista a alto nivel de la arquitectura de la aplicación:

![Overview](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/arquitecturaAut.png)

La aplicación del proyecto sera construida e Angular 8, la cual sera desplegada en Firebase donde se utilizaran algunos recursos como: 

**Realtime Database**, es una base de datos NoSql en la nube la cual permite almacenar y sincronizar datos en tiempo real, en este caso información de los resultados de las pruebas ejecutadas para una aplicación dada.

**Autenticación**, esta utilidad nos permite mantener diferentes usuarios autenticados con para poder manejar diferentes perfiles de pruebas y mantener los resultados de las mismas mas organizados y seguros.

**Hosting**, finalmente usaremos el servicio de hosting para desplegar la aplicación y tener acceso desde cualquier navegador.

Finalmente contara con un service worker el cual permitirá mantener el contenido estático en cache permitiendo tener mejores tiempos de respuesta en ejecución.

## Arquitectura para probar aplicaciones móviles

Para las aplicaciones móviles, se tiene planeado implementar unos scripts de pruebas que van a interactuar con la aplicación bajo pruebas a través de distintas herramientas.

A continuación se ilustra una vista a alto nivel de la arquitectura de la aplicación:

![Arquitectura Movil](https://github.com/miso4208-pruebas-automaticas/proyecto-hangover/blob/master/docs/images/Arquitectura%20movil.jpg)

**Selenium Webdriver**, permite enviar los Scripts de prueba al servidor de appium a través del protocolo JSON Wire

**Appium**, es un framework de automatización de pruebas que permit probar aplicaciones nativas, móviles e híbridas tanto para iOS y Android utilizando el protocolo WebDriver, es decir, la API de Selenium.

**UIAutomator**, expone una serie de APIs que permiten crear pruebas de UI, que realizan interacciones en aplicaciones de usuario o de sistema.

**Espresso**, es un framework de pruebas que permite ejecutar scripts que interaccionen con la UI, hace pruebas de tipo caja negra.

**AWS Device Farm**, herramienta ofrecida por Amazon Web Services que permite crear granjas virtuales de dispositivos para realizar las pruebas de forma mas eficiente.


