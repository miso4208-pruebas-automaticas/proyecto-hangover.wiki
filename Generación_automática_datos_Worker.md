## ENDPOINTS:

| Nº | Endpoint                        | Request   | Descripción |
|---|---------------------------------|-----------|-------------|
| 1 | http://localhost:8007/test/cypress_random_data | peticion tipo post| Generar pruebas a habitica web con cypress y generación de datos automáticos con Mockaroo, como parametro recibe el número de ejecuciones|

### CURL

curl -X POST \
  http://localhost:8007/test/cypress_random_data \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: 3f35bf8c-adb9-c107-c49c-d146906a4cfd' \
  -d '{
	"items":2
}'