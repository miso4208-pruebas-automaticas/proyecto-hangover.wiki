## ENDPOINTS:

| Nº | Endpoint                        | Request   | Descripción |
|---|---------------------------------|-----------|-------------|
| 1 | https://my.api.mockaroo.com/users_calendula/{cantidad_datos}.json?key=ec487890 | peticion tipo get| Generar  datos automáticos para pruebas de registro en calendula|
| 2 | https://my.api.mockaroo.com/users/{cantidad_datos}.json?key=ec487890 | peticion tipo get| Generar  datos automáticos para pruebas de registro en habitica|

Se realiza la integración con el API  de mockaroo, creando dos esquemas, uno para habitica registro, incluye nombre, email, id, password, y un esquema para el registro de Calendula que genera id y username. Para ambos casos se consutruye el API, que sera el que generara el consumo y se tiene como dato de entrada la cantidad de datos que se quieren generar, devolviendo la información en formato JSON.

La llave de mockaro para consumos y que se envia como query string es: ec487890