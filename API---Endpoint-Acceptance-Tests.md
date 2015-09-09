Route | Method | 401 | 415 | 400 | 406 
----- | ------ | --- | --- | --- | ---

### `401`

Endpoint/method should return HTTP 401 (Unauthorized) if no HTTP Basic Auth credentials present, or present but do not match.

### `415`

Endpoint/method should return HTTP 415 (Unsupported Media Type) if `Content-Type` header is not `application/json`. For invalid request bodies, see `400`.

### `400`

Endpoint/method should return HTTP 400 (Bad Request) if the request body is not valid JSON or if the request body fails endpoint-specific validations.

### `406`

Endpoint/method should return HTTP 406 (Not Acceptable) if the `Accept` header is not `application/json`.

In the case of `/report` endpoints, `text/csv` and `application/csv` are also acceptable.


