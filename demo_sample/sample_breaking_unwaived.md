## spec-gate: API breaking-change report

- **Baseline:** `fixtures/v1.0.json`
- **Head:** `fixtures/v1.1.json`
- **Waivers:** `fixtures/waivers.json`
- **Gate:** **FAIL — 13 unwaived breaking change(s)**

| Status | Count |
| --- | ---: |
| BREAKING (unwaived) | 13 |
| WAIVED | 1 |
| ADDITIVE | 5 |
| NON_BREAKING | 0 |
| Total | 19 |

### Breaking changes (14)

| ID | Change | Location | Status | Approval |
| --- | --- | --- | --- | --- |
| `ENUM_NARROWED:GET:/pets:200:items:[]:status` | Response property 'status' enum narrowed: values were removed ("pending"). | `GET /pets :: 200 application/json :: items[] :: status` | BREAKING | — |
| `METHOD_REMOVED:DELETE:/pets/{petId}` | HTTP method DELETE was removed from '/pets/{petId}'. | `DELETE /pets/{petId}` | WAIVED | Demo Platform Lead / API-142 / Removed after a 90-day deprecation notice in the synthetic fixture (expires 2099-12-31) |
| `NULLABLE_WIDENED:GET:/pets:200:items:[]:age` | Response property 'age' now allows null; consumers must handle it. | `GET /pets :: 200 application/json :: items[] :: age` | BREAKING | — |
| `PARAMETER_ADDED_REQUIRED:GET:/pets:query:limit` | New required query parameter 'limit' was added. | `GET /pets :: query limit` | BREAKING | — |
| `PARAMETER_BECAME_REQUIRED:GET:/pets:query:tag` | query parameter 'tag' changed from optional to required. | `GET /pets :: query tag` | BREAKING | — |
| `PARAMETER_TYPE_CHANGED:GET:/pets:query:tag` | Type of query parameter 'tag' changed from string to integer. | `GET /pets :: query tag` | BREAKING | — |
| `PATH_REMOVED:/legacy` | Path '/legacy' was removed. | `path /legacy` | BREAKING | — |
| `PROPERTY_TYPE_CHANGED:GET:/pets:200:items:[]:id` | Type of 'id' changed from string to integer. | `GET /pets :: 200 application/json :: items[] :: id` | BREAKING | — |
| `PROPERTY_TYPE_CHANGED:POST:/pets:age` | Type of 'age' changed from integer to string. | `POST /pets :: requestBody application/json :: age` | BREAKING | — |
| `REQUEST_BODY_REQUIRED_ADDED:POST:/pets` | Request body changed from optional to required. | `POST /pets :: requestBody` | BREAKING | — |
| `REQUEST_BODY_REQUIRED_FIELD_ADDED:POST:/pets:birthdate` | Required request body field 'birthdate' was added. | `POST /pets :: requestBody application/json :: birthdate` | BREAKING | — |
| `RESPONSE_PROPERTY_REMOVED:GET:/pets:200:items:[]:nickname` | Response property 'nickname' was removed. Clients may still read it. | `GET /pets :: 200 application/json :: items[] :: nickname` | BREAKING | — |
| `RESPONSE_REMOVED:PATCH:/pets/{petId}:202` | Response status code 202 was removed (2xx responses are part of the client contract). | `PATCH /pets/{petId} :: 202` | BREAKING | — |
| `SECURITY_REQUIREMENT_ADDED:GET:/pets/{petId}:bearerAuth` | New security requirement added: bearerAuth. | `GET /pets/{petId}` | BREAKING | — |

### Additive / non-breaking changes (5)

| ID | Change | Location |
| --- | --- | --- |
| `ENDPOINT_ADDED:GET:/health` | New endpoint GET '/health' was added. | `GET /health` |
| `OPTIONAL_PARAMETER_ADDED:GET:/pets:query:sort` | New optional query parameter 'sort' was added. | `GET /pets :: query sort` |
| `OPTIONAL_REQUEST_FIELD_ADDED:POST:/pets:color` | Optional request field 'color' was added. | `POST /pets :: requestBody application/json :: color` |
| `OPTIONAL_RESPONSE_FIELD_ADDED:GET:/pets:200:items:[]:createdAt` | Optional response field 'createdAt' was added. | `GET /pets :: 200 application/json :: items[] :: createdAt` |
| `OPTIONAL_RESPONSE_FIELD_ADDED:PATCH:/pets/{petId}:200:updatedAt` | Optional response field 'updatedAt' was added. | `PATCH /pets/{petId} :: 200 application/json :: updatedAt` |

### Waiver notes

- **EXPIRED** `PATH_REMOVED:/legacy`: approved by Demo Platform Lead, expired 2020-01-01, reason: This deliberate expired waiver demonstrates CI failure after expiry.

_Generated locally by spec-gate v1.0.0 — deterministic, no network calls._
