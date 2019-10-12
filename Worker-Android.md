## ENDPOINTS:

| Nº | Endpoint                        | Request   | Descripción |
|---|---------------------------------|-----------|-------------|
| 1 | /test/random | { "app": <CALENDULA ó HABITICA>, "number": <numero de ejecuciones>, "code": <código único de prueba>, "path_project": ruta de despliegue/worker_monkey_adb"}| Generar Random testing para la aplicación seleccionada, enviando el número de ejecuciones de forma parametrizable|

## cURL`s Ejemplo:

**Endpoint : 1**

curl -X POST \
  http://localhost:8002/test/random \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 122' \
  -H 'Content-Type: application/json' \
  -H 'Host: localhost:8002' \
  -H 'Postman-Token: 98304c09-8617-42c3-bc68-ab5ae61ac027,018d8b40-b459-4d20-850f-09f02858d219' \
  -H 'User-Agent: PostmanRuntime/7.16.3' \
  -H 'cache-control: no-cache' \
  -d '{
	"app":"CALENDULA",
	"number":20,
	"code":1232,
	"path_project":"/Users/adriana.bonilla/Documents/u/worker_monkey_adb"
}'
