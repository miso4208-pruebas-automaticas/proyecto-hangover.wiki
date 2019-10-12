## ENDPOINTS:

| Nº | Endpoint                        | Request   | Descripción |
|---|---------------------------------|-----------|-------------|
| 1 | /test/calabash | { "app": <CALENDULA ó HABITICA>, "code": <código único de prueba>, "path_project": ruta de despliegue/worker_monkey_adb"}| Corre script calabash para la aplicación seleccionada|

## cURL`s Ejemplo:

**Endpoint : 1**

curl -X POST \
  http://localhost:8001/test/calabash \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 121' \
  -H 'Content-Type: application/json' \
  -H 'Host: localhost:8002' \
  -H 'Postman-Token: fc3e28d7-d07a-45bc-bd3e-5742480b199a,4c013a1b-bffe-4162-bda8-f0db2c4f74a7' \
  -H 'User-Agent: PostmanRuntime/7.16.3' \
  -H 'cache-control: no-cache' \
  -d '{
	"app":"HABITICA",
	"code":1232,
	"path_project":"/Users/adriana.bonilla/Documents/u/worker_monkey_adb"
}'