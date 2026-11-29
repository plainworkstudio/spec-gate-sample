## spec-gate: API breaking-change report

- **Baseline:** `fixtures/v1.0.json`
- **Head:** `fixtures/v1.1.json`
- **Waivers:** `fixtures/waivers_all.json`
- **Gate:** **PASS — no unwaived breaking changes**

| Status | Count |
| --- | ---: |
| BREAKING (unwaived) | 0 |
| WAIVED | 14 |
| ADDITIVE | 5 |
| NON_BREAKING | 0 |
| Total | 19 |

### Breaking changes (14)

| ID | Change | Location | Status | Approval |
| --- | --- | --- | --- | --- |
| `ENUM_NARROWED:GET:/pets:200:items:[]:status` | Response property 'status' enum narrowed: values were removed ("pending"). | `GET /pets :: 200 application/json :: items[] :: status` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `METHOD_REMOVED:DELETE:/pets/{petId}` | HTTP method DELETE was removed from '/pets/{petId}'. | `DELETE /pets/{petId}` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `NULLABLE_WIDENED:GET:/pets:200:items:[]:age` | Response property 'age' now allows null; consumers must handle it. | `GET /pets :: 200 application/json :: items[] :: age` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PARAMETER_ADDED_REQUIRED:GET:/pets:query:limit` | New required query parameter 'limit' was added. | `GET /pets :: query limit` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PARAMETER_BECAME_REQUIRED:GET:/pets:query:tag` | query parameter 'tag' changed from optional to required. | `GET /pets :: query tag` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PARAMETER_TYPE_CHANGED:GET:/pets:query:tag` | Type of query parameter 'tag' changed from string to integer. | `GET /pets :: query tag` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PATH_REMOVED:/legacy` | Path '/legacy' was removed. | `path /legacy` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PROPERTY_TYPE_CHANGED:GET:/pets:200:items:[]:id` | Type of 'id' changed from string to integer. | `GET /pets :: 200 application/json :: items[] :: id` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `PROPERTY_TYPE_CHANGED:POST:/pets:age` | Type of 'age' changed from integer to string. | `POST /pets :: requestBody application/json :: age` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `REQUEST_BODY_REQUIRED_ADDED:POST:/pets` | Request body changed from optional to required. | `POST /pets :: requestBody` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `REQUEST_BODY_REQUIRED_FIELD_ADDED:POST:/pets:birthdate` | Required request body field 'birthdate' was added. | `POST /pets :: requestBody application/json :: birthdate` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `RESPONSE_PROPERTY_REMOVED:GET:/pets:200:items:[]:nickname` | Response property 'nickname' was removed. Clients may still read it. | `GET /pets :: 200 application/json :: items[] :: nickname` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `RESPONSE_REMOVED:PATCH:/pets/{petId}:202` | Response status code 202 was removed (2xx responses are part of the client contract). | `PATCH /pets/{petId} :: 202` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |
| `SECURITY_REQUIREMENT_ADDED:GET:/pets/{petId}:bearerAuth` | New security requirement added: bearerAuth. | `GET /pets/{petId}` | WAIVED | Demo API owner / DEMO-001 / Synthetic demo approval for the fixture regression suite (expires 2099-12-31) |

### Additive / non-breaking changes (5)

| ID | Change | Location |
| --- | --- | --- |
| `ENDPOINT_ADDED:GET:/health` | New endpoint GET '/health' was added. | `GET /health` |
| `OPTIONAL_PARAMETER_ADDED:GET:/pets:query:sort` | New optional query parameter 'sort' was added. | `GET /pets :: query sort` |
| `OPTIONAL_REQUEST_FIELD_ADDED:POST:/pets:color` | Optional request field 'color' was added. | `POST /pets :: requestBody application/json :: color` |
| `OPTIONAL_RESPONSE_FIELD_ADDED:GET:/pets:200:items:[]:createdAt` | Optional response field 'createdAt' was added. | `GET /pets :: 200 application/json :: items[] :: createdAt` |
| `OPTIONAL_RESPONSE_FIELD_ADDED:PATCH:/pets/{petId}:200:updatedAt` | Optional response field 'updatedAt' was added. | `PATCH /pets/{petId} :: 200 application/json :: updatedAt` |

_Generated locally by spec-gate v1.0.0 — deterministic, no network calls._
