## ENDPOINTS:

| Nº | Endpoint                        | Request   | Descripción |
|---|---------------------------------|-----------|-------------|
| 1 | /execute/test | {"aplication":"","level": "","type": "","subType": "","numberExecution":,"code":""}| Dispara la ejecución de las pruebas y valida que worker se debe ejecutar|
| 2 | /execute/report | {"aplication":"","level":"","type":"","subType":"","code":""}| A partir de los datos de la prueba se obtiene el reporte correspondiente|

## cURL`s Ejemplo:

**Endpoint : 1**

curl -X POST \
  http://localhost:5000/execute/test \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 148' \
  -H 'Content-Type: application/json' \
  -H 'Cookie: JSESSIONID=B0EC762440DBB81357208D4782FD8C34' \
  -H 'Host: localhost:5000' \
  -H 'Postman-Token: 9407359d-fd73-4bcf-80a8-086c42217547,52b0ff22-3b29-4610-b6cf-7850bcba6abb' \
  -H 'User-Agent: PostmanRuntime/7.17.1' \
  -H 'cache-control: no-cache' \
  -d '{
    "aplication":"HABITICA",
    "level": "sistema",
    "type": "E2E",
    "subType": "random",
    "numberExecution":2,
    "code":"123456"
}'

**Endpoint : 2**

curl -X POST \
  http://localhost:5000/execute/report \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 103' \
  -H 'Content-Type: application/json' \
  -H 'Cookie: JSESSIONID=B0EC762440DBB81357208D4782FD8C34' \
  -H 'Host: localhost:5000' \
  -H 'Postman-Token: 86e7505d-8799-4f79-a154-0cd90304edae,8ad66ccf-433d-48db-ba2d-ce25ca4099f7' \
  -H 'User-Agent: PostmanRuntime/7.17.1' \
  -H 'cache-control: no-cache' \
  -d '{
	"aplication":"CALENDULA",
	"level":"Sistema",
	"type":"E2E",
	"subType":"BDD",
	"code":"ulc1ayxjl"
}'