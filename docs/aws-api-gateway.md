# AWS API Gateway — configuración de reemplazo

Este documento describe la configuración de AWS API Gateway que reemplaza al
API Gateway propio (Spring Cloud Gateway) de este repositorio.

## Flujo final

```text
Frontend React
      │ HTTPS
      ▼
AWS API Gateway (HTTP API v2)
      │ VPC Link
      ▼
ALB interno
      │
      ▼
BFF (ECS, subred privada, puerto 8090)
      │
      ├──────────────► MS Pacientes  (8082)
      ├──────────────► MS Datos Médicos (8083)
      └──────────────► MS Auth       (8081)
```

AWS API Gateway **no** conoce ni integra con los microservicios: su único
backend es el BFF.

## Tipo de API

**HTTP API (apigatewayv2)**, no REST API:

- soporta integración privada por VPC Link hacia un ALB interno;
- proxy transparente (`http_proxy`) que preserva método, path, query string,
  headers y body sin plantillas de mapeo;
- CORS gestionado de forma declarativa;
- coste y latencia menores que REST API, y no se necesitan planes de uso ni
  API keys.

## Rutas

| Ruta pública        | Método | Integración                                    |
| ------------------- | ------ | ---------------------------------------------- |
| `/api/{proxy+}`     | ANY    | `http://<alb-interno>/bff/{proxy}` vía VPC Link |
| `/api/health`       | GET    | `http://<alb-interno>/bff/auth/health`          |

El prefijo público es `/api`; internamente se reescribe a `/bff` con
`overwrite:path`, de modo que el frontend no conoce la estructura interna.

Mapeo resultante (los paths del BFF salen de sus controllers):

```text
POST /api/auth/login          → BFF /bff/auth/login          → MS Auth
GET  /api/pacientes           → BFF /bff/pacientes           → MS Pacientes
GET  /api/signos-vitales      → BFF /bff/signos-vitales      → MS Datos Médicos
GET  /api/fichas | /controles | /evoluciones | /examenes |
     /indicaciones | /medicamentos | /antropometrias         → MS Datos Médicos
```

## Integración con el BFF

- **Tipo:** `HTTP_PROXY`, `connectionType: VPC_LINK`.
- **VPC Link:** en las subredes privadas de la VPC, con un security group que
  permita salida al security group del ALB interno.
- **ALB interno:** listener HTTP :80 → target group del servicio ECS del BFF
  (puerto 8090), health check `GET /bff/auth/health`.
- **Timeout:** 29 s (máximo de API Gateway).
- El BFF **no** debe tener IP pública ni ALB público: sólo debe aceptar
  tráfico desde el security group del VPC Link/ALB interno.

## Propagación de headers

`http_proxy` reenvía los headers de la petición tal cual, incluido
`Authorization: Bearer <JWT>`. No se define ninguna transformación que los
elimine.

```text
Frontend → (Authorization) → AWS API Gateway → BFF → Microservicio
```

## Autorización

**No** se configura JWT authorizer nativo en esta etapa. Motivos, derivados de
la implementación real del MS Auth:

- los tokens se firman con **HS256 y clave simétrica compartida** (`jwt.secret`);
  el JWT authorizer de HTTP API requiere un emisor OIDC con JWKS público;
- la validación real del MS Auth incluye una **blacklist de tokens revocados**
  en base de datos (logout), semántica que un authorizer nativo no reproduce;
- duplicar la validación rompería la revocación (un token revocado seguiría
  siendo aceptado en el perímetro).

La validación se mantiene donde ya existe: MS Auth (`/auth/validate`) y los
filtros JWT de MS Pacientes y MS Datos Médicos. El BFF sólo propaga el token.
Un JWT ausente o inválido produce **401** desde el microservicio y el BFF
preserva ese status.

Migración futura recomendada si se quiere validar en el perímetro: emitir los
tokens con clave asimétrica (RS256) y exponer un JWKS, o usar un **Lambda
authorizer** que llame a `/auth/validate` (respetando la blacklist).

## CORS

Se configura en AWS API Gateway, con orígenes explícitos (sin comodín):

```text
allowOrigins: https://<dominio-del-frontend>
allowMethods: GET, POST, PUT, PATCH, DELETE, OPTIONS
allowHeaders: Authorization, Content-Type
allowCredentials: true
```

El CORS del BFF queda restringido a `cors.allowed-origins`, cuyo valor por
defecto en producción es vacío (el navegador nunca habla directo con el BFF).

## Throttling y observabilidad

- **Stage** `$default` con auto-deploy.
- Throttling por stage: `throttlingRateLimit` y `throttlingBurstLimit`
  (valores iniciales sugeridos: 100 rps / 200 burst; ajustar con datos reales).
- **Access logs** a CloudWatch, incluyendo `$context.requestId`, que se envía
  al BFF y permite correlacionar la traza
  `AWS API Gateway → BFF → microservicio`.

## Variables y placeholders

`infra/aws-api-gateway.openapi.yaml` usa estos placeholders:

| Placeholder                  | Descripción                                     |
| ---------------------------- | ----------------------------------------------- |
| `${FRONTEND_ORIGIN}`         | Origen del frontend autorizado por CORS          |
| `${VPC_LINK_ID}`             | ID del VPC Link hacia las subredes privadas      |
| `${INTERNAL_ALB_LISTENER_ARN}` | ARN del listener del ALB interno del BFF       |

Importación:

```bash
aws apigatewayv2 import-api --body file://infra/aws-api-gateway.openapi.yaml
```

## Variables de entorno del BFF (ECS)

```properties
SPRING_PROFILES_ACTIVE=prod
AUTH_SERVICE_URL=http://<dns-interno-auth>:8081
PACIENTES_SERVICE_URL=http://<dns-interno-pacientes>:8082
DATOS_MEDICOS_SERVICE_URL=http://<dns-interno-datos-medicos>:8083
CORS_ALLOWED_ORIGINS=            # vacío: el CORS lo resuelve AWS API Gateway
```

## Variables del frontend

```properties
VITE_API_BASE_URL=https://<api-id>.execute-api.<region>.amazonaws.com/api
```

Debe inyectarse en build time. En el workflow `ci-cd.yml` del frontend hay que
reemplazar `VITE_BFF_URL` por `VITE_API_BASE_URL`, tomándolo de una GitHub
Variable (`${{ vars.VITE_API_BASE_URL }}`) tanto en el paso `npm run build`
como en los `build-args` de la imagen Docker.

## Retiro del gateway propio

1. Desplegar el BFF con las nuevas variables `*_SERVICE_URL`.
2. Crear el VPC Link, el ALB interno y la HTTP API con este documento.
3. Publicar el frontend con `VITE_API_BASE_URL`.
4. Verificar el flujo completo (auth, pacientes, datos médicos).
5. Escalar a 0 el servicio ECS `api-gateway` y eliminar su ALB público.
6. Deshabilitar el workflow de despliegue de este repositorio.
