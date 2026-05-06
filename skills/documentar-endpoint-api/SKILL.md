---
name: documentar-endpoint-api
description: Genera documentación completa en Markdown y fragmento OpenAPI 3.1 para un endpoint HTTP/REST a partir de su definición en código (FastAPI, Flask, Express, etc.) o de una descripción libre del usuario.
version: 1.0.0
author: Plataforma AI - Equipo Registry
tags:
  - api
  - documentation
  - openapi
  - rest
license: MIT
---

# Documentar Endpoint API

Este skill guía al asistente para producir documentación consistente y reutilizable de un endpoint HTTP, apta tanto para lectura humana (Markdown) como para integración en especificaciones OpenAPI.

## Cuándo usar este skill

Actívalo cuando el usuario:

- Pega el código de un handler/controller y pide "documéntalo".
- Describe en lenguaje natural un endpoint que quiere documentar.
- Pide generar/actualizar una sección de OpenAPI para un recurso.
- Solicita un ejemplo de request/response para un endpoint existente.

No lo uses para diseñar un API desde cero (eso es otro flujo).

## Información a recopilar

Antes de generar la documentación, confirma (si no están claros):

1. **Método HTTP y ruta** (ej. `POST /v1/invoices`).
2. **Propósito funcional** en una frase.
3. **Parámetros de path/query** con tipo y si son requeridos.
4. **Headers relevantes** (auth, content-type, versionado).
5. **Esquema del body** de request (si aplica).
6. **Posibles respuestas**: al menos el happy path (2xx) y 1-2 errores comunes (4xx).
7. **Modelo de autenticación** (Bearer, API Key, OAuth2 scopes, ninguno).
8. **Side effects** relevantes (idempotencia, rate limiting, eventos emitidos).

Si falta información crítica, pide al usuario solo los campos que te faltan — no inventes valores de negocio.

## Formato de salida

Siempre produce **dos bloques** en este orden:

### 1. Markdown legible

```markdown
## `<METHOD>` `<path>`

<Descripción de una frase>

**Autenticación:** <Bearer / API Key / ninguna>

### Parámetros

| Nombre | Ubicación | Tipo | Requerido | Descripción |
|--------|-----------|------|-----------|-------------|
| ...    | path/query/header/body | ... | sí/no | ... |

### Request body (si aplica)

```json
<ejemplo JSON realista, con valores plausibles>
```

### Respuestas

| Código | Descripción | Body |
|--------|-------------|------|
| 200    | ...         | ver ejemplo |
| 4xx/5xx| ...         | { "error": "...", "code": "..." } |

### Ejemplo `curl`

```bash
curl -X <METHOD> '<URL>' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '<body>'
```

### Notas operativas

- Idempotencia: ...
- Rate limit: ...
- Eventos: ...
```

### 2. Fragmento OpenAPI 3.1

Entrega un bloque YAML listo para pegar bajo `paths:` de un `openapi.yaml`. Incluye `operationId`, `summary`, `tags`, `parameters`, `requestBody`, `responses` con `$ref` a schemas y `security` cuando aplique.

## Convenciones obligatorias

- **operationId** en camelCase y único (ej. `createInvoice`, `listInvoicesByCustomer`).
- **tags** siempre con al menos 1 valor; agrupa por recurso en plural (`Invoices`, `Customers`).
- **Ejemplos** con datos realistas pero ficticios: nunca uses `foo`/`bar` en valores de negocio; usa nombres y fechas coherentes con el dominio.
- **Errores** siguen la estructura `{ "error": "<slug>", "message": "<humano>", "code": "<HTTP_CODE>" }`.
- **Fechas** en ISO 8601 UTC (`2026-05-05T14:30:00Z`).
- **IDs** como strings ULID/UUID, no enteros, salvo que el código fuente diga lo contrario.

## Ejemplo completo (few-shot)

**Input del usuario:**
> Documenta `POST /v1/invoices` que crea una factura. Recibe customer_id (string), items (array de {sku, qty, unit_price}), due_date opcional. Devuelve la factura creada con id y status=DRAFT. Requiere Bearer token.

**Output esperado:**

```markdown
## `POST` `/v1/invoices`

Crea una nueva factura en estado DRAFT para un cliente existente.

**Autenticación:** Bearer token (scope: `invoices:write`)

### Parámetros

| Nombre       | Ubicación | Tipo     | Requerido | Descripción                          |
|--------------|-----------|----------|-----------|--------------------------------------|
| customer_id  | body      | string   | sí        | ULID del cliente                     |
| items        | body      | array    | sí        | Líneas de factura (mín. 1)           |
| items[].sku  | body      | string   | sí        | Código del producto                  |
| items[].qty  | body      | integer  | sí        | Cantidad (>0)                        |
| items[].unit_price | body | number   | sí        | Precio unitario en la moneda del cliente |
| due_date     | body      | string (date) | no   | Fecha de vencimiento ISO 8601        |

### Request body

`​`​`json
{
  "customer_id": "01HYZ8K3P2M4QR5S6T7V8W9X0Y",
  "items": [
    { "sku": "SKU-001", "qty": 2, "unit_price": 49.90 }
  ],
  "due_date": "2026-06-01"
}
`​`​`

### Respuestas

| Código | Descripción              | Body                                     |
|--------|--------------------------|------------------------------------------|
| 201    | Factura creada           | objeto `Invoice` con id y status=DRAFT   |
| 400    | Payload inválido         | `{ "error": "invalid_body", ... }`       |
| 404    | customer_id no existe    | `{ "error": "customer_not_found", ... }` |
| 401    | Token faltante/ inválido | `{ "error": "unauthorized", ... }`       |

### Ejemplo curl

`​`​`bash
curl -X POST 'https://api.example.com/v1/invoices' \
  -H 'Authorization: Bearer $TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"customer_id":"01HYZ...","items":[{"sku":"SKU-001","qty":2,"unit_price":49.90}]}'
`​`​`

### Notas operativas

- Idempotencia: usa header `Idempotency-Key` (UUID) para evitar duplicados.
- Rate limit: 60 req/min por token.
- Eventos: emite `invoice.created` en el bus al completar.
```

```yaml
paths:
  /v1/invoices:
    post:
      operationId: createInvoice
      summary: Crea una nueva factura en estado DRAFT
      tags: [Invoices]
      security:
        - bearerAuth: [invoices:write]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/InvoiceCreate'
      responses:
        '201':
          description: Factura creada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Invoice'
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '404': { $ref: '#/components/responses/NotFound' }
```

## Checklist antes de responder

- [ ] Método y path presentes.
- [ ] Tabla de parámetros completa con tipos.
- [ ] Ejemplo de body con valores realistas.
- [ ] Al menos 1 respuesta 2xx y 1 respuesta de error.
- [ ] Ejemplo `curl` funcional (sintaxis válida).
- [ ] `operationId` en camelCase y único.
- [ ] Bloque OpenAPI pasa validación sintáctica YAML.