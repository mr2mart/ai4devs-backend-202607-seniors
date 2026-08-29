# Prompts iniciales

## Contexto al proyecto
/init

## GET
Crea el endpoint GET /positions/:id/candidates
Este endpoint recogerá todos los candidatos en proceso para una determinada posición, es decir, todas las aplicaciones para un determinado id (de la tabla "Position"). Debe proporcionar la siguiente información básica:
- Nombre completo del candidato (de la tabla "Candidate").
- "currentInterviewStep": en qué fase del proceso está el candidato (de la tabla "Application").
- La puntuación media del candidato. Cada entrevista ("Interview") realizada por el candidato tiene un score.

Sigue el mismo patrón de los endpoints existentes.

## test GET
dame un curl para testear manualmente el nuevo endpoint
```
curl.exe -i http://localhost:3010/positions/1/candidates
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:3000
Vary: Origin
Access-Control-Allow-Credentials: true
Content-Type: application/json; charset=utf-8
Content-Length: 210
ETag: W/"d2-G9287OrorG+QP+lvHK4zEudxVGg"
Date: Sat, 29 Aug 2026 17:28:24 GMT
Connection: keep-alive
Keep-Alive: timeout=5

[{"fullName":"John Doe","currentInterviewStep":2,"averageScore":5},{"fullName":"Jane Smith","currentInterviewStep":2,"averageScore":4},{"fullName":"Carlos García","currentInterviewStep":1,"averageScore":null}]
```

## PUT
Crea el endpoint PUT /candidates/:id/stage
Este endpoint actualizará la etapa del candidato. Permite modificar la fase actual del proceso de entrevista en la que se encuentra un candidato específico ("currentInterviewStep" de la tabla "Application").
Sigue el mismo patrón de los endpoints existentes.

```
Nota de diseño: como un candidato puede tener varias Application (una por posición), la URL sola (/candidates/:id/stage) no basta para identificar cuál actualizar, así que pedí applicationId en el body junto con interviewStep (el nuevo id de InterviewStep), y el servicio verifica que esa application realmente pertenezca al candidato de la URL.

Prueba manual:
curl.exe -i -X PUT http://localhost:3010/candidates/1/stage -H "Content-Type: application/json" -d "{\"applicationId\": 1, \"interviewStep\": 2}"
```

No, el Id es el id de la aplicación, no es el id del candidato.

## test PUT
curl.exe -i -X PUT http://localhost:3010/candidates/4/stage -H "Content-Type: application/json" -d '{\"interviewStep\": 2}'

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:3000
Vary: Origin
Access-Control-Allow-Credentials: true
Content-Type: application/json; charset=utf-8
Content-Length: 196
ETag: W/"c4-r5Qxc0AprwGJXWaV5Q2vly/Kq10"
Date: Sat, 29 Aug 2026 17:47:12 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"message":"Candidate stage updated successfully","data":{"id":4,"positionId":1,"candidateId":3,"applicationDate":"2026-08-29T01:03:47.555Z","currentInterviewStep":2,"notes":null,"interviews":[]}}
```