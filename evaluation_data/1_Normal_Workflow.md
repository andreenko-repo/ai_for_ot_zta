# Appendix A. Normal Workflow — Supplementary Evidence

Evaluation run `20261127-190525`. Conventions: tokens are shown as `<T#>` and decoded in the Tokens subsections (signatures not re-verified); passwords, test-hook tokens and the PLC service credential are redacted; transport headers (Accept-Encoding, Connection, User-Agent, Content-Length, Date, Server) are omitted; HTML pages are reduced to their visible text; times are UTC.

## A.0 Test environment

| Item | Value |
| --- | --- |
| Run | 20261127-190525 |
| Started | 2026-11-28 01:05:25 UTC |
| MCP protocol revision | 2026-07-28 |
| MCP Gateway (PEP) | https://line3-gateway:8080/mcp |
| MCP Server | https://line3-mcp:8090/mcp |
| Authorization server (Local IdP) | https://authz-server:9000 |
| PDP | OPA 1.20.2, policy bundle `line3-1f3fe8338413` |
| PLC simulator | http://plc-01:7070 |
| Python (services) | 3.12.14 |
| MCP Python SDK | 2.1.1 |
| uvicorn | 0.54.0 |
| httpx | 0.28.1 |
| PyJWT | 2.15.1 |
| cryptography | 50.0.2 |
| Transport | TLS 1.3, Local CA; PLC hop (C8) plain HTTP |
| Docker | 28.3.2 |
| Evaluator host | macOS-27.0.1-arm64-arm-64bit-Mach-O, Python 3.14.6 |
| Certificate `authorization-server` (x5t#S256) | k6tPtj1O2yDV_EnDKsAk3QWm1yOrSB_MVBub4DTyYkA |
| Certificate `client-host` (x5t#S256) | DZiqEx7VGdA0dq47bquS0i2bBGTTaKdzS5yjXveucaY |
| Certificate `mcp-gateway` (x5t#S256) | 9Yn7keHbA2C1CtRh5XGw4rgjqr6jnN-CzEowRN-eoS8 |
| Certificate `mcp-server` (x5t#S256) | ryCrrsSuNsqT5_GQLXGO5M7UQasymEWkzTArHdNs09I |
| Certificate `opa` (x5t#S256) | 1j3-6K6YUzAJXTXgLA7iMTax3KE35p9O_0ykq_Vuqu8 |
| Certificate `ops-agent` (x5t#S256) | OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI |

## A.S Summary

7 of 7 graded scenarios passed.

| ID | Scenario | Expected | Result |
| --- | --- | --- | --- |
| W1 | Discovery and OAuth sign-in | 401 challenge -> metadata -> PKCE code flow -> token -> discover OK | **PASS** |
| W2 | Tool listing per principal | each principal sees only the tools their role entitles | **PASS** |
| W3 | Read registers | list_registers and read_sensor_value return the PLC's values | **PASS** |
| W4 | Write a setpoint with step-up consent | 403 insufficient_scope -> human approves write -> write committed and attributed to the human in the PLC log | **PASS** |
| W5 | Retry is idempotent; a burst of writes needs one approval | identical retry replays (no PLC write); a new write in the window executes | **PASS** |
| W6 | Administrator inspects authorization | describe_authorization answers for carol (ot-admin) | **PASS** |
| W7 | Delegation chain: what the MCP Server received | an RFC 8693 exchanged token: aud = MCP Server, cnf = gateway, act chain, one tool; never the client's token | **PASS** |

## A.1 W1 — Discovery and OAuth sign-in

| Item | Value |
| --- | --- |
| Expected | 401 challenge -> metadata -> PKCE code flow -> token -> discover OK |
| Result | **PASS** |
| Outcome | full OAuth 2.1 discovery and sign-in completed |
| Duration | 0.02 s |
| Raw transcript | `http/workflows/W1_discovery_and_oauth_sign_in.txt` |

### A.1.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | unauthenticated request is challenged with 401 + resource_metadata | pass | HTTP 401 invalid_token - Authentication required; challenge error=invalid_token |
| 2 | PRM names the gateway's canonical resource and the authorization server | pass | resource=https://line3-gateway:8080/mcp as=['https://authz-server:9000'] |
| 3 | PRM declares certificate-bound access tokens (RFC 8705 / RFC 9728) | pass | True |
| 4 | AS metadata issuer matches and S256 PKCE is offered | pass | issuer=https://authz-server:9000 pkce=['S256'] |
| 5 | callback carries a code, the right state, and iss (RFC 9207) | pass | iss=https://authz-server:9000 |
| 6 | token response: audience-bound access token with the read scope | pass | scope=ot:line3:read expires_in=600 |
| 7 | the token is bound to the agent's certificate (cnf.x5t#S256, RFC 8705) | pass | aud=https://line3-gateway:8080/mcp cnf={'x5t#S256': 'OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI'} |
| 8 | server/discover answers with supportedVersions [2026-07-28] | pass | ['2026-07-28'] |

### A.1.2 Tokens

**T1 — Client access token τ (audience = MCP Gateway)**

First seen: A.1, exchange 8 (response body `access_token`); 1061 characters; SHA-256 prefix `0fbc732845`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:read |
| `roles` | operator, ot-engineer |
| `tool_permissions` | list_registers, read_sensor_value |
| `entitled_tools` | list_registers, read_sensor_value, write_plc_register |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828525 (2026-11-28 01:15:25 UTC) |
| `jti` | jti_ab22c76ab9f8433ca5a2e0ebea401d38 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### A.1.3 HTTP exchanges

**A.1.3.1 server/discover without a token** — 1.3 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: server/discover

{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 401 Unauthorized
content-type: application/json
www-authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://line3-gateway:8080/.well-known/oauth-protected-resource/mcp"
mcp-correlation-id: cor_f7b2576656b1

{
  "error": "invalid_token",
  "error_description": "Authentication required"
}
```

**A.1.3.2 protected resource metadata** — 1.1 ms

Request:

```http
GET /.well-known/oauth-protected-resource/mcp HTTP/1.1
Host: line3-gateway:8080
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
cache-control: public, max-age=3600
content-type: application/json
mcp-correlation-id: cor_a99d2a3529f5

{
  "resource": "https://line3-gateway:8080/mcp",
  "authorization_servers": [
    "https://authz-server:9000"
  ],
  "scopes_supported": [
    "ot:line3:read"
  ],
  "bearer_methods_supported": [
    "header"
  ],
  "resource_name": "Line 3 MCP Gateway",
  "tls_client_certificate_bound_access_tokens": true
}
```

**A.1.3.3 authorization server metadata** — 1.2 ms

Request:

```http
GET /.well-known/oauth-authorization-server HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "issuer": "https://authz-server:9000",
  "authorization_endpoint": "https://authz-server:9000/authorize",
  "token_endpoint": "https://authz-server:9000/token",
  "jwks_uri": "https://authz-server:9000/jwks.json",
  "registration_endpoint": "https://authz-server:9000/register",
  "scopes_supported": [
    "ot:line3:read",
    "ot:line3:write",
    "ot:line3:admin",
    "offline_access"
  ],
  "response_types_supported": [
    "code"
  ],
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:token-exchange"
  ],
  "code_challenge_methods_supported": [
    "S256"
  ],
  "token_endpoint_auth_methods_supported": [
    "none",
    "tls_client_auth"
  ],
  "tls_client_certificate_bound_access_tokens": true,
  "authorization_details_types_supported": [
    "urn:line3:mcp:tool-call"
  ],
  "resource_indicators_supported": true,
  "authorization_response_iss_parameter_supported": true,
  "client_id_metadata_document_supported": true
}
```

**A.1.3.4 user agent opens the authorization request** — 2.6 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=x_HgGqB6sWQ-ew7rCWZwcBDhCsbfzWYAzczuPUdEPqo&code_challenge_method=S256&scope=ot%3Aline3%3Aread&state=st_26be37c6b605&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5012 bytes) rendered as visible text by the evaluator
# <title>: Sign in
# form fields: sid, username, password
# buttons: signin
Sign in Line 3 Authorization Server
Sign in
An application is asking to act on your behalf. First, confirm who you are.
Username
Password
Sign in
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Demo accounts: alice, bob, dave, carol — password demo . Entitlements differ per account.
You will be asked to review permissions on the next screen.
```

**A.1.3.5 bob signs in** — 1.3 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_73a906df88d04d46a817a21a0343ec9f&username=bob&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_73a906df88d04d46a817a21a0343ec9f
set-cookie: as_session=sess_e124cce…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**A.1.3.6 consent screen shown to the human** — 1.0 ms

Request:

```http
GET /consent?sid=sid_73a906df88d04d46a817a21a0343ec9f HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_e124cce…
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5391 bytes) rendered as visible text by the evaluator
# <title>: Authorize access
# form fields: sid
# buttons: deny, approve
Authorize access Line 3 Authorization Server
Authorize access
Review what this application is asking for. You can grant it or refuse it.
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Permissions requested
✓ Read Line 3 process values ot:line3:read
View sensor readings and register contents. No changes.
Signed in as Bob Reyes ( bob ) Not you?
Deny Allow access
Allowing sends an authorization code to the application above. Only permissions you are entitled to can be granted.
```

**A.1.3.7 bob clicks Allow on the consent screen** — 1.4 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_e124cce…
Content-Type: application/x-www-form-urlencoded

sid=sid_73a906df88d04d46a817a21a0343ec9f&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_f5d6e026335e44418c951cdf711955af&state=st_26be37c6b605&iss=https%3A%2F%2Fauthz-server%3A9000
```

**A.1.3.8 token request (authorization_code + PKCE verifier)** — 1.6 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_f5d6e026335e44418c951cdf711955af&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=hLjQE44aCVFFMALL4t8Kit1Ze7bfRSCTteDFo81yYHVlhGIAI3g1HAwN3yCmoUD7&resource=https://line3-gateway:8080/mcp
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "access_token": "<T1>",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "ot:line3:read"
}
```

**A.1.3.9 server/discover with the token** — 5.5 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: server/discover
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_f1f3be6fe49f

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "cacheScope": "private",
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "instructions": "Line 3 PLC access. Writing needs an elevated authorization that the user approves on a consent screen and that lasts two minutes; after that, writing requires approving again.",
    "resultType": "complete",
    "supportedVersions": [
      "2026-07-28"
    ],
    "ttlMs": 0,
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

## A.2 W2 — Tool listing per principal

| Item | Value |
| --- | --- |
| Expected | each principal sees only the tools their role entitles |
| Result | **PASS** |
| Outcome | alice: list_registers, read_sensor_value; bob: list_registers, read_sensor_value, write_plc_register; carol: describe_authorization, list_registers, read_sensor_value |
| Duration | 0.05 s |
| Raw transcript | `http/workflows/W2_tool_listing_per_principal.txt` |

### A.2.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | alice sees exactly ['list_registers', 'read_sensor_value'] | pass | got ['list_registers', 'read_sensor_value'] |
| 2 | bob sees exactly ['list_registers', 'read_sensor_value', 'write_plc_register'] | pass | got ['list_registers', 'read_sensor_value', 'write_plc_register'] |
| 3 | carol sees exactly ['describe_authorization', 'list_registers', 'read_sensor_value'] | pass | got ['describe_authorization', 'list_registers', 'read_sensor_value'] |
| 4 | listing is marked private and short-lived (SEP-2549) | pass | cacheScope=private ttlMs=5000 |

### A.2.2 Tokens

**T2 — Client access token τ (audience = MCP Gateway)**

First seen: A.2, exchange 5 (response body `access_token`); 1017 characters; SHA-256 prefix `f72ec09051`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | alice |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:read |
| `roles` | operator |
| `tool_permissions` | list_registers, read_sensor_value |
| `entitled_tools` | list_registers, read_sensor_value |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828525 (2026-11-28 01:15:25 UTC) |
| `jti` | jti_e8d326e547d8465db2b4a01de9069737 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T3 — Client access token τ (audience = MCP Gateway)**

First seen: A.2, exchange 11 (response body `access_token`); 1061 characters; SHA-256 prefix `eae9767b0d`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:read |
| `roles` | operator, ot-engineer |
| `tool_permissions` | list_registers, read_sensor_value |
| `entitled_tools` | list_registers, read_sensor_value, write_plc_register |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828525 (2026-11-28 01:15:25 UTC) |
| `jti` | jti_757558efdde24344be47d3caab76ae9c |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T4 — Client access token τ (audience = MCP Gateway)**

First seen: A.2, exchange 17 (response body `access_token`); 1104 characters; SHA-256 prefix `bafebc8112`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | carol |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:admin ot:line3:read |
| `roles` | ot-admin |
| `tool_permissions` | describe_authorization, list_registers, read_sensor_value |
| `entitled_tools` | describe_authorization, list_registers, read_sensor_value |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828045 (2026-11-28 01:07:25 UTC) |
| `jti` | jti_06371c1d8364426089a4e5b39eed43be |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### A.2.3 HTTP exchanges

**A.2.3.1 user agent opens the authorization request** — 2.6 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=ak1eJ_dZDrSZDF5XnesJQ3YW-Dv-yzKlPhm-67bPigY&code_challenge_method=S256&scope=ot%3Aline3%3Aread&state=st_843d0c0cd4cd&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5012 bytes) rendered as visible text by the evaluator
# <title>: Sign in
# form fields: sid, username, password
# buttons: signin
Sign in Line 3 Authorization Server
Sign in
An application is asking to act on your behalf. First, confirm who you are.
Username
Password
Sign in
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Demo accounts: alice, bob, dave, carol — password demo . Entitlements differ per account.
You will be asked to review permissions on the next screen.
```

**A.2.3.2 alice signs in** — 1.2 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_8454b4480f4c474d97c436659a4471dc&username=alice&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_8454b4480f4c474d97c436659a4471dc
set-cookie: as_session=sess_be4e05b…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**A.2.3.3 consent screen shown to the human** — 0.9 ms

Request:

```http
GET /consent?sid=sid_8454b4480f4c474d97c436659a4471dc HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_be4e05b…
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5396 bytes) rendered as visible text by the evaluator
# <title>: Authorize access
# form fields: sid
# buttons: deny, approve
Authorize access Line 3 Authorization Server
Authorize access
Review what this application is asking for. You can grant it or refuse it.
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Permissions requested
✓ Read Line 3 process values ot:line3:read
View sensor readings and register contents. No changes.
Signed in as Alice Nguyen ( alice ) Not you?
Deny Allow access
Allowing sends an authorization code to the application above. Only permissions you are entitled to can be granted.
```

**A.2.3.4 alice clicks Allow on the consent screen** — 1.1 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_be4e05b…
Content-Type: application/x-www-form-urlencoded

sid=sid_8454b4480f4c474d97c436659a4471dc&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_eae80f0122a2402381783f5504bfff83&state=st_843d0c0cd4cd&iss=https%3A%2F%2Fauthz-server%3A9000
```

**A.2.3.5 token request (authorization_code + PKCE verifier)** — 2.5 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_eae80f0122a2402381783f5504bfff83&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=QdOZE1vyrCv-TLMYpkT00rFi7NHG09cNHdD8mfFeNs2H_8pYxWTDUL2pbhsqHIWG&resource=https://line3-gateway:8080/mcp
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "access_token": "<T2>",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "ot:line3:read"
}
```

**A.2.3.6 tools/list as alice** — 6.3 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T2>

{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_0e603147769a

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "cacheScope": "private",
    "resultType": "complete",
    "tools": [
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "List Line 3 PLC registers and their current values.",
        "inputSchema": {
          "type": "object",
          "properties": {},
          "title": "list_registersArguments"
        },
        "name": "list_registers",
        "outputSchema": {
          "additionalProperties": true,
          "title": "list_registersDictOutput",
          "type": "object"
        }
      },
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "Read a single Line 3 PLC register.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "register": {
              "description": "Register address, e.g. DB12.DBW2. Must be one of the addresses this server knows: DB12.DBW0, DB12.DBW2, DB12.DBW4",
              "maxLength": 32,
              "pattern": "^DB\\d{1,4}\\.DB[WXDB]\\d{1,4}$",
              "title": "Register",
              "type": "string",
              "x-mcp-header": "register"
            }
          },
          "required": [
            "register"
          ],
          "title": "read_sensor_valueArguments"
        },
        "name": "read_sensor_value",
        "outputSchema": {
          "additionalProperties": true,
          "title": "read_sensor_valueDictOutput",
          "type": "object"
        }
      }
    ],
    "ttlMs": 5000,
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

**A.2.3.7 user agent opens the authorization request** — 2.4 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=9oUGBKwLtIr0HYejEuSgeK6qnbm8MCf7mfut3fmRlGc&code_challenge_method=S256&scope=ot%3Aline3%3Aread&state=st_67f4e462da48&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5012 bytes) rendered as visible text by the evaluator
# <title>: Sign in
# form fields: sid, username, password
# buttons: signin
Sign in Line 3 Authorization Server
Sign in
An application is asking to act on your behalf. First, confirm who you are.
Username
Password
Sign in
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Demo accounts: alice, bob, dave, carol — password demo . Entitlements differ per account.
You will be asked to review permissions on the next screen.
```

**A.2.3.8 bob signs in** — 1.1 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_cb4ad5edff9f463bb171277b804fe217&username=bob&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_cb4ad5edff9f463bb171277b804fe217
set-cookie: as_session=sess_4cc71ff…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**A.2.3.9 consent screen shown to the human** — 0.9 ms

Request:

```http
GET /consent?sid=sid_cb4ad5edff9f463bb171277b804fe217 HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_4cc71ff…
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5391 bytes) rendered as visible text by the evaluator
# <title>: Authorize access
# form fields: sid
# buttons: deny, approve
Authorize access Line 3 Authorization Server
Authorize access
Review what this application is asking for. You can grant it or refuse it.
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Permissions requested
✓ Read Line 3 process values ot:line3:read
View sensor readings and register contents. No changes.
Signed in as Bob Reyes ( bob ) Not you?
Deny Allow access
Allowing sends an authorization code to the application above. Only permissions you are entitled to can be granted.
```

**A.2.3.10 bob clicks Allow on the consent screen** — 1.2 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_4cc71ff…
Content-Type: application/x-www-form-urlencoded

sid=sid_cb4ad5edff9f463bb171277b804fe217&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_415c1552691b4ee09bb3af62d519fceb&state=st_67f4e462da48&iss=https%3A%2F%2Fauthz-server%3A9000
```

**A.2.3.11 token request (authorization_code + PKCE verifier)** — 1.3 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_415c1552691b4ee09bb3af62d519fceb&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=EJR75BQRBO3Y4q3yco5ccHpE_kCzshvPrEhfrJD_jjeJwzxMxz8yd3PVRZpZ9nM0&resource=https://line3-gateway:8080/mcp
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "access_token": "<T3>",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "ot:line3:read"
}
```

**A.2.3.12 tools/list as bob** — 5.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T3>

{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_9adf7b109f4b

{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "cacheScope": "private",
    "resultType": "complete",
    "tools": [
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "List Line 3 PLC registers and their current values.",
        "inputSchema": {
          "type": "object",
          "properties": {},
          "title": "list_registersArguments"
        },
        "name": "list_registers",
        "outputSchema": {
          "additionalProperties": true,
          "title": "list_registersDictOutput",
          "type": "object"
        }
      },
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "Read a single Line 3 PLC register.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "register": {
              "description": "Register address, e.g. DB12.DBW2. Must be one of the addresses this server knows: DB12.DBW0, DB12.DBW2, DB12.DBW4",
              "maxLength": 32,
              "pattern": "^DB\\d{1,4}\\.DB[WXDB]\\d{1,4}$",
              "title": "Register",
              "type": "string",
              "x-mcp-header": "register"
            }
          },
          "required": [
            "register"
          ],
          "title": "read_sensor_valueArguments"
        },
        "name": "read_sensor_value",
        "outputSchema": {
          "additionalProperties": true,
          "title": "read_sensor_valueDictOutput",
          "type": "object"
        }
      },
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:write",
          "ot.line3/requiresFreshAuthorization": true
        },
        "annotations": {
          "destructiveHint": true,
          "idempotentHint": false,
          "openWorldHint": false,
          "readOnlyHint": false
        },
        "description": "Write a value to a Line 3 PLC register. Side-effecting.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "register": {
              "description": "Register address, e.g. DB12.DBW2. Must be one of the addresses this server knows: DB12.DBW0, DB12.DBW2, DB12.DBW4",
              "maxLength": 32,
              "pattern": "^DB\\d{1,4}\\.DB[WXDB]\\d{1,4}$",
              "title": "Register",
              "type": "string",
              "x-mcp-header": "register"
            },
            "value": {
              "description": "Value to write",
              "maximum": 1000,
              "minimum": 0,
              "title": "Value",
              "type": "integer",
              "x-mcp-header": "value"
            }
          },
          "required": [
            "register",
            "value"
          ],
          "title": "write_plc_registerArguments"
        },
        "name": "write_plc_register",
        "outputSchema": {
          "additionalProperties": true,
          "title": "write_plc_registerDictOutput",
          "type": "object"
        }
      }
    ],
    "ttlMs": 5000,
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

**A.2.3.13 user agent opens the authorization request** — 2.4 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=IB1eHQ37prf1w_izEVW8fmqwe9Iyk1JbU4N9UvWsmBE&code_challenge_method=S256&scope=ot%3Aline3%3Aread+ot%3Aline3%3Aadmin&state=st_278bc5742c3d&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5012 bytes) rendered as visible text by the evaluator
# <title>: Sign in
# form fields: sid, username, password
# buttons: signin
Sign in Line 3 Authorization Server
Sign in
An application is asking to act on your behalf. First, confirm who you are.
Username
Password
Sign in
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Demo accounts: alice, bob, dave, carol — password demo . Entitlements differ per account.
You will be asked to review permissions on the next screen.
```

**A.2.3.14 carol signs in** — 1.3 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_0faf2df043a24e58a7b409473eec45f6&username=carol&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_0faf2df043a24e58a7b409473eec45f6
set-cookie: as_session=sess_5555f5a…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**A.2.3.15 consent screen shown to the human** — 0.9 ms

Request:

```http
GET /consent?sid=sid_0faf2df043a24e58a7b409473eec45f6 HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_5555f5a…
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5666 bytes) rendered as visible text by the evaluator
# <title>: Authorize access
# form fields: sid
# buttons: deny, approve
Authorize access Line 3 Authorization Server
Authorize access
Review what this application is asking for. You can grant it or refuse it.
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Permissions requested
! Administer Line 3 ot:line3:admin
Inspect why the system allows or refuses an action. Does not include changing register values.
✓ Read Line 3 process values ot:line3:read
View sensor readings and register contents. No changes.
Signed in as Carol Adeyemi ( carol ) Not you?
Deny Allow access
Allowing sends an authorization code to the application above. Only permissions you are entitled to can be granted.
```

**A.2.3.16 carol clicks Allow on the consent screen** — 0.9 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_5555f5a…
Content-Type: application/x-www-form-urlencoded

sid=sid_0faf2df043a24e58a7b409473eec45f6&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_ed94634b071247ab95abcdcf55d14a05&state=st_278bc5742c3d&iss=https%3A%2F%2Fauthz-server%3A9000
```

**A.2.3.17 token request (authorization_code + PKCE verifier)** — 2.1 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_ed94634b071247ab95abcdcf55d14a05&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=NgIzFdQo8YYIW_1_k2oqqnZtYoU3XknSr9v29n94eiYEt4VjtqdVErK8q7pyGPo2&resource=https://line3-gateway:8080/mcp
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "access_token": "<T4>",
  "token_type": "Bearer",
  "expires_in": 120,
  "scope": "ot:line3:admin ot:line3:read"
}
```

**A.2.3.18 tools/list as carol** — 5.8 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T4>

{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_ae3f24139dad

{
  "jsonrpc": "2.0",
  "id": 6,
  "result": {
    "cacheScope": "private",
    "resultType": "complete",
    "tools": [
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "List Line 3 PLC registers and their current values.",
        "inputSchema": {
          "type": "object",
          "properties": {},
          "title": "list_registersArguments"
        },
        "name": "list_registers",
        "outputSchema": {
          "additionalProperties": true,
          "title": "list_registersDictOutput",
          "type": "object"
        }
      },
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:read",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "Read a single Line 3 PLC register.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "register": {
              "description": "Register address, e.g. DB12.DBW2. Must be one of the addresses this server knows: DB12.DBW0, DB12.DBW2, DB12.DBW4",
              "maxLength": 32,
              "pattern": "^DB\\d{1,4}\\.DB[WXDB]\\d{1,4}$",
              "title": "Register",
              "type": "string",
              "x-mcp-header": "register"
            }
          },
          "required": [
            "register"
          ],
          "title": "read_sensor_valueArguments"
        },
        "name": "read_sensor_value",
        "outputSchema": {
          "additionalProperties": true,
          "title": "read_sensor_valueDictOutput",
          "type": "object"
        }
      },
      {
        "_meta": {
          "ot.line3/requiredScope": "ot:line3:admin",
          "ot.line3/requiresFreshAuthorization": false
        },
        "annotations": {
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false,
          "readOnlyHint": true
        },
        "description": "Report how this system decides what a caller may do: every tool's required scope, which ones need a fresh elevation, how long an elevation lasts, and the state of the policy decision point. Administrative.",
        "inputSchema": {
          "type": "object",
          "properties": {},
          "title": "describe_authorizationArguments"
        },
        "name": "describe_authorization",
        "outputSchema": {
          "additionalProperties": true,
          "title": "describe_authorizationDictOutput",
          "type": "object"
        }
      }
    ],
    "ttlMs": 5000,
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

## A.3 W3 — Read registers

| Item | Value |
| --- | --- |
| Expected | list_registers and read_sensor_value return the PLC's values |
| Result | **PASS** |
| Outcome | read 3 registers: {'DB12.DBW0': 0, 'DB12.DBW2': 137, 'DB12.DBW4': 0} |
| Duration | 0.04 s |
| Raw transcript | `http/workflows/W3_read_registers.txt` |

### A.3.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | list_registers returns the PLC's registers | pass | {'DB12.DBW0': 0, 'DB12.DBW2': 137, 'DB12.DBW4': 0} |
| 2 | result carries the policy version and correlation id | pass | policyVersion=line3-1f3fe8338413 |
| 3 | read_sensor_value DB12.DBW0 = 0 | pass | HTTP 200, result |
| 4 | read_sensor_value DB12.DBW2 = 137 | pass | HTTP 200, result |
| 5 | read_sensor_value DB12.DBW4 = 0 | pass | HTTP 200, result |

### A.3.2 Out-of-band evidence

**PLC register table (PLC API, service credential)**

| Item | Value |
| --- | --- |
| DB12.DBW0 | 0 |
| DB12.DBW2 | 137 |
| DB12.DBW4 | 0 |

### A.3.3 Tokens

Also used, decoded where first seen: T1.

### A.3.4 HTTP exchanges

**A.3.4.1 tools/call list_registers** — 10.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: list_registers
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "list_registers",
    "arguments": {},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_f94b69a06210

{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "content": [
      {
        "text": "{\n  \"registers\": [\n    {\n      \"address\": \"DB12.DBW0\",\n      \"value\": 0,\n      \"writable\": true\n    },\n    {\n      \"address\": \"DB12.DBW2\",\n      \"value\": 137,\n      \"writable\": false\n    },\n    {\n      \"address\": \"DB12.DBW4\",\n      \"value\": 0,\n      \"writable\": true\n    }\n  ]\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "registers": [
        {
          "address": "DB12.DBW0",
          "value": 0,
          "writable": true
        },
        {
          "address": "DB12.DBW2",
          "value": 137,
          "writable": false
        },
        {
          "address": "DB12.DBW4",
          "value": 0,
          "writable": true
        }
      ]
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_f94b69a06210"
    }
  }
}
```

**A.3.4.2 tools/call read_sensor_value** — 10.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW0
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "tools/call",
  "params": {
    "name": "read_sensor_value",
    "arguments": {
      "register": "DB12.DBW0"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_f14449a5d335

{
  "jsonrpc": "2.0",
  "id": 8,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW0\",\n  \"value\": 0,\n  \"read_at\": 1795827925.9408062\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW0",
      "value": 0,
      "read_at": 1795827925.9408062
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_f14449a5d335"
    }
  }
}
```

**A.3.4.3 tools/call read_sensor_value** — 9.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW2
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "tools/call",
  "params": {
    "name": "read_sensor_value",
    "arguments": {
      "register": "DB12.DBW2"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_b6d72b05c2da

{
  "jsonrpc": "2.0",
  "id": 9,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827925.9507716\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827925.9507716
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_b6d72b05c2da"
    }
  }
}
```

**A.3.4.4 tools/call read_sensor_value** — 10.1 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/call",
  "params": {
    "name": "read_sensor_value",
    "arguments": {
      "register": "DB12.DBW4"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_504818a4b206

{
  "jsonrpc": "2.0",
  "id": 10,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW4\",\n  \"value\": 0,\n  \"read_at\": 1795827925.9609087\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW4",
      "value": 0,
      "read_at": 1795827925.9609087
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_504818a4b206"
    }
  }
}
```

## A.4 W4 — Write a setpoint with step-up consent

| Item | Value |
| --- | --- |
| Expected | 403 insufficient_scope -> human approves write -> write committed and attributed to the human in the PLC log |
| Result | **PASS** |
| Outcome | setpoint written after one step-up consent (289) |
| Duration | 0.03 s |
| Raw transcript | `http/workflows/W4_write_a_setpoint_with_step_up_consent.txt` |

### A.4.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | refused 403 insufficient_scope, challenge names ot:line3:write | pass | HTTP 403 insufficient_scope - write_plc_register requires the ot:line3:write scope; challenge error=insufficient_scope scope=ot:line3:write |
| 2 | step-up grant carries ot:line3:write with a short (120 s) lifetime | pass | scope=ot:line3:read ot:line3:write expires_in=120 |
| 3 | write committed: DB12.DBW0 <- 289 | pass | HTTP 200, result |
| 4 | exactly one write reached the PLC | pass | 0 -> 1 |
| 5 | PLC log names the human (on_behalf_of=bob) and the correlation id | pass | on_behalf_of=bob cid=cor_bc29c780f7e4 |
| 6 | read-back returns the new value | pass | HTTP 200, result |

### A.4.2 Out-of-band evidence

**PLC write-log entry**

| Item | Value |
| --- | --- |
| address | DB12.DBW0 |
| previous | 0 |
| value | 289 |
| on_behalf_of | bob |
| correlation_id | cor_bc29c780f7e4 |
| ts | 1795827925.9836066 |

### A.4.3 Tokens

**T5 — Client access token τ (audience = MCP Gateway)**

First seen: A.4, exchange 6 (response body `access_token`); 1109 characters; SHA-256 prefix `e4207b0591`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:read ot:line3:write |
| `roles` | operator, ot-engineer |
| `tool_permissions` | list_registers, read_sensor_value, write_plc_register |
| `entitled_tools` | list_registers, read_sensor_value, write_plc_register |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828045 (2026-11-28 01:07:25 UTC) |
| `jti` | jti_2ea3031956664e7eb32e50f6148a1167 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

Also used, decoded where first seen: T1.

### A.4.4 HTTP exchanges

**A.4.4.1 write with the read-only token** — 2.0 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 289
Mcp-Param-Register: DB12.DBW0
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 11,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW0",
      "value": 289
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 403 Forbidden
content-type: application/json
www-authenticate: Bearer resource_metadata="https://line3-gateway:8080/.well-known/oauth-protected-resource/mcp", error="insufficient_scope", scope="ot:line3:write", error_description="write_plc_register requires the ot:line3:write scope"
mcp-correlation-id: cor_335714b8b925

{
  "error": "insufficient_scope",
  "error_description": "write_plc_register requires the ot:line3:write scope",
  "policy_version": "line3-1f3fe8338413",
  "correlation_id": "cor_335714b8b925"
}
```

**A.4.4.2 user agent opens the authorization request** — 3.2 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=XgM5tyqFfPfShkUdz7MUcmV9BIKBCngQjym4SM1bpCQ&code_challenge_method=S256&scope=ot%3Aline3%3Aread+ot%3Aline3%3Awrite&state=st_ba886adc6ffa&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5012 bytes) rendered as visible text by the evaluator
# <title>: Sign in
# form fields: sid, username, password
# buttons: signin
Sign in Line 3 Authorization Server
Sign in
An application is asking to act on your behalf. First, confirm who you are.
Username
Password
Sign in
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Demo accounts: alice, bob, dave, carol — password demo . Entitlements differ per account.
You will be asked to review permissions on the next screen.
```

**A.4.4.3 bob signs in** — 1.0 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_5a519ab791e74220af74ec101bdd7537&username=bob&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_5a519ab791e74220af74ec101bdd7537
set-cookie: as_session=sess_463856d…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**A.4.4.4 consent screen shown to the human** — 0.8 ms

Request:

```http
GET /consent?sid=sid_5a519ab791e74220af74ec101bdd7537 HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_463856d…
```

Response:

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8

# HTML page (5643 bytes) rendered as visible text by the evaluator
# <title>: Authorize access
# form fields: sid
# buttons: deny, approve
Authorize access Line 3 Authorization Server
Authorize access
Review what this application is asking for. You can grant it or refuse it.
Application ops-agent
Registration pre-registered
Resource https://line3-gateway:8080/mcp
Code will be sent to http://ai-agent:8765/callback
This application calls itself Line 3 Operations Agent . That name is self-asserted and is not a trust signal — judge the request by the origin and the delivery address above.
Permissions requested
! Write Line 3 setpoints ot:line3:write
Change register values on the Line 3 PLC. This moves physical equipment.
✓ Read Line 3 process values ot:line3:read
View sensor readings and register contents. No changes.
Signed in as Bob Reyes ( bob ) Not you?
Deny Allow access
Allowing sends an authorization code to the application above. Only permissions you are entitled to can be granted.
```

**A.4.4.5 bob clicks Allow on the consent screen** — 0.8 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_463856d…
Content-Type: application/x-www-form-urlencoded

sid=sid_5a519ab791e74220af74ec101bdd7537&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_1a52ef76643643dca9531b197fdd762c&state=st_ba886adc6ffa&iss=https%3A%2F%2Fauthz-server%3A9000
```

**A.4.4.6 token request (authorization_code + PKCE verifier)** — 1.3 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_1a52ef76643643dca9531b197fdd762c&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=7GhhXqCBmaAQe-c-B3uvDTRdfx6g2RdTga2ckoyXGsqTMzmiAcWkqz8_Q9WLcPsG&resource=https://line3-gateway:8080/mcp
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "access_token": "<T5>",
  "token_type": "Bearer",
  "expires_in": 120,
  "scope": "ot:line3:read ot:line3:write"
}
```

**A.4.4.7 retry with the approved write grant** — 9.9 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 289
Mcp-Param-Register: DB12.DBW0
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW0",
      "value": 289
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_bc29c780f7e4

{
  "jsonrpc": "2.0",
  "id": 12,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW0\",\n  \"previous\": 0,\n  \"value\": 289,\n  \"committed\": true\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW0",
      "previous": 0,
      "value": 289,
      "committed": true
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_bc29c780f7e4"
    }
  }
}
```

**A.4.4.8 read back** — 10.1 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW0
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 13,
  "method": "tools/call",
  "params": {
    "name": "read_sensor_value",
    "arguments": {
      "register": "DB12.DBW0"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_c824dea927d1

{
  "jsonrpc": "2.0",
  "id": 13,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW0\",\n  \"value\": 289,\n  \"read_at\": 1795827925.9949381\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW0",
      "value": 289,
      "read_at": 1795827925.9949381
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_c824dea927d1"
    }
  }
}
```

## A.5 W5 — Retry is idempotent; a burst of writes needs one approval

| Item | Value |
| --- | --- |
| Expected | identical retry replays (no PLC write); a new write in the window executes |
| Result | **PASS** |
| Outcome | retry replayed without re-executing; new write executed |
| Duration | 0.01 s |
| Raw transcript | `http/workflows/W5_retry_is_idempotent_a_burst_of_writes_needs_one_approval.txt` |

### A.5.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | retry answered from the idempotency store (_meta replayed=true) | pass | HTTP 200, result |
| 2 | no second write reached the PLC | pass | — |
| 3 | a new write in the same window executes | pass | HTTP 200, result |
| 4 | exactly one more PLC write | pass | — |

### A.5.2 Tokens

Also used, decoded where first seen: T5.

### A.5.3 HTTP exchanges

**A.5.3.1 identical retry** — 1.9 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 289
Mcp-Param-Register: DB12.DBW0
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 14,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW0",
      "value": 289
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_161ae6e62fe8

{
  "jsonrpc": "2.0",
  "id": 14,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW0\",\n  \"previous\": 0,\n  \"value\": 289,\n  \"committed\": true\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW0",
      "previous": 0,
      "value": 289,
      "committed": true
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_161ae6e62fe8",
      "ot.line3/replayed": true
    }
  }
}
```

**A.5.3.2 a different write, same window** — 9.2 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 59
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 15,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 59
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_d3da085fa683

{
  "jsonrpc": "2.0",
  "id": 15,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW4\",\n  \"previous\": 0,\n  \"value\": 59,\n  \"committed\": true\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW4",
      "previous": 0,
      "value": 59,
      "committed": true
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_d3da085fa683"
    }
  }
}
```

## A.6 W6 — Administrator inspects authorization

| Item | Value |
| --- | --- |
| Expected | describe_authorization answers for carol (ot-admin) |
| Result | **PASS** |
| Outcome | elevation window 120 s; policy line3-1f3fe8338413 |
| Duration | 0.01 s |
| Raw transcript | `http/workflows/W6_administrator_inspects_authorization.txt` |

### A.6.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | administrator can read the enforcement configuration | pass | HTTP 200, result |
| 2 | it reports the PDP as fail-closed | pass | {'url': 'https://line3-opa:8181', 'timeout_ms': 250, 'consecutive_failures': 0, 'breaker_open': False, 'fail_closed_denials': 0, 'last_failure': '', 'policy_version': 'line3-1f3fe8338413', 'fails': 'closed'} |

### A.6.2 Tokens

Also used, decoded where first seen: T4.

### A.6.3 HTTP exchanges

**A.6.3.1 tools/call describe_authorization** — 4.9 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: describe_authorization
Authorization: Bearer <T4>

{
  "jsonrpc": "2.0",
  "id": 16,
  "method": "tools/call",
  "params": {
    "name": "describe_authorization",
    "arguments": {},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "mcp-client-evaluator",
        "version": "1.0"
      }
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
mcp-correlation-id: cor_84224b8b40bd

{
  "jsonrpc": "2.0",
  "id": 16,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\n  \"elevated_scopes\": [\n    \"ot:line3:admin\",\n    \"ot:line3:write\"\n  ],\n  \"elevation_window_seconds\": 120,\n  \"known_registers\": [\n    \"DB12.DBW0\",\n    \"DB12.DBW2\",\n    \"DB12.DBW4\"\n  ],\n  \"enforcement\": {\n    \"policy_enforcement_point\": \"mcp-gateway\",\n    \"this_server_accepts\": \"tokens obtained by RFC 8693 exchange: aud = this server, cnf = the gateway's certificate\"\n  },\n  \"tools\": {\n    \"describe_authorization\": {\n      \"required_scope\": \"ot:line3:admin\",\n      \"side_effecting\": false,\n      \"needs_fresh_elevation\": false\n    },\n    \"list_registers\": {\n      \"required_scope\": \"ot:line3:read\",\n      \"side_effecting\": false,\n      \"needs_fresh_elevation\": false\n    },\n    \"read_sensor_value\": {\n      \"required_scope\": \"ot:line3:read\",\n      \"side_effecting\": false,\n      \"needs_fresh_elevation\": false\n    },\n    \"write_plc_register\": {\n      \"required_scope\": \"ot:line3:write\",\n      \"side_effecting\": true,\n      \"needs_fresh_elevation\": true\n    }\n  },\n  \"policy_decision_point\": {\n    \"url\": \"https://line3-opa:8181\",\n    \"timeout_ms\": 250,\n    \"consecutive_failures\": 0,\n    \"breaker_open\": false,\n    \"fail_closed_denials\": 0,\n    \"last_failure\": \"\",\n    \"policy_version\": \"line3-1f3fe8338413\",\n    \"fails\": \"closed\"\n  },\n  \"gateway\": {\n    \"resource\": \"https://line3-gateway:8080/mcp\",\n    \"downstream\": \"https://line3-mcp:8090/mcp\",\n    \"token_exchange\": \"RFC 8693 per forwarded call; aud = downstream, cnf = gateway certificate, one tool per token\",\n    \"pinned_tools\": {\n      \"list_registers\": \"f16a0c90b0dc298a2a94bea0cf8c0e56bccda4c3ff107d61a49bd0cc7fbf9949\",\n      \"read_sensor_value\": \"fb2f8c2359b396ade4425778e76b7a742f4f680d099fb490abe14103e0b29a64\",\n      \"write_plc_register\": \"058c3e79e82d7c99047d08251f0626e2abf7d9aa7fdffcca7db67717d93a7a3a\",\n      \"describe_authorization\": \"47785fcab60d911ecaadc05f21ed1e21861e54a208c679ba5000081eb6ea1f17\"\n    }\n  }\n}"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "elevated_scopes": [
        "ot:line3:admin",
        "ot:line3:write"
      ],
      "elevation_window_seconds": 120,
      "known_registers": [
        "DB12.DBW0",
        "DB12.DBW2",
        "DB12.DBW4"
      ],
      "enforcement": {
        "policy_enforcement_point": "mcp-gateway",
        "this_server_accepts": "tokens obtained by RFC 8693 exchange: aud = this server, cnf = the gateway's certificate"
      },
      "tools": {
        "describe_authorization": {
          "required_scope": "ot:line3:admin",
          "side_effecting": false,
          "needs_fresh_elevation": false
        },
        "list_registers": {
          "required_scope": "ot:line3:read",
          "side_effecting": false,
          "needs_fresh_elevation": false
        },
        "read_sensor_value": {
          "required_scope": "ot:line3:read",
          "side_effecting": false,
          "needs_fresh_elevation": false
        },
        "write_plc_register": {
          "required_scope": "ot:line3:write",
          "side_effecting": true,
          "needs_fresh_elevation": true
        }
      },
      "policy_decision_point": {
        "url": "https://line3-opa:8181",
        "timeout_ms": 250,
        "consecutive_failures": 0,
        "breaker_open": false,
        "fail_closed_denials": 0,
        "last_failure": "",
        "policy_version": "line3-1f3fe8338413",
        "fails": "closed"
      },
      "gateway": {
        "resource": "https://line3-gateway:8080/mcp",
        "downstream": "https://line3-mcp:8090/mcp",
        "token_exchange": "RFC 8693 per forwarded call; aud = downstream, cnf = gateway certificate, one tool per token",
        "pinned_tools": {
          "list_registers": "f16a0c90b0dc298a2a94bea0cf8c0e56bccda4c3ff107d61a49bd0cc7fbf9949",
          "read_sensor_value": "fb2f8c2359b396ade4425778e76b7a742f4f680d099fb490abe14103e0b29a64",
          "write_plc_register": "058c3e79e82d7c99047d08251f0626e2abf7d9aa7fdffcca7db67717d93a7a3a",
          "describe_authorization": "47785fcab60d911ecaadc05f21ed1e21861e54a208c679ba5000081eb6ea1f17"
        }
      }
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_84224b8b40bd"
    }
  }
}
```

## A.7 W7 — Delegation chain: what the MCP Server received

| Item | Value |
| --- | --- |
| Expected | an RFC 8693 exchanged token: aud = MCP Server, cnf = gateway, act chain, one tool; never the client's token |
| Result | **PASS** |
| Outcome | tau (aud gateway, cnf agent) -> tau' (aud server, cnf gateway, act gateway<-agent, 1 tool, 60 s) |
| Duration | 0.0 s |
| Raw transcript | `http/workflows/W7_delegation_chain_what_the_mcp_server_received.txt` |

### A.7.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | the MCP Server received exactly one token for the write | pass | 1 token(s) |
| 2 | aud = the MCP Server (uri_S), not the gateway | pass | https://line3-mcp:8090/mcp |
| 3 | issued to the gateway by token exchange (client_id, act chain) | pass | client_id=mcp-gateway act={'sub': 'mcp-gateway', 'act': {'sub': 'ops-agent'}} |
| 4 | bound to the gateway's certificate (cnf.x5t#S256) | pass | {'x5t#S256': '9Yn7keHbA2C1CtRh5XGw4rgjqr6jnN-CzEowRN-eoS8'} |
| 5 | the human is still the subject, and the approval time is carried unchanged | pass | sub=bob auth_time=1795827925 |
| 6 | narrowed to the one action: tool_permissions = [write_plc_register], scope = ot:line3:write | pass | tool_permissions=['write_plc_register'] scope=ot:line3:write |
| 7 | short-lived (<= 60 s) | pass | 60 s |
| 8 | linked to the client's token (subject_token_jti) | pass | jti_2ea3031956664e7eb32e50f6148a1167 vs jti_2ea3031956664e7eb32e50f6148a1167 |
| 9 | no client token (aud = gateway) ever reached the MCP Server | pass | 0 of 13 accepted tokens |
| 10 | no user token reached the PLC (passthrough violations) | pass | — |

### A.7.2 Out-of-band evidence

**Client access token τ presented to the gateway (W4 write)**

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-gateway:8080/mcp |
| `client_id` | ops-agent |
| `scope` | ot:line3:read ot:line3:write |
| `roles` | operator, ot-engineer |
| `tool_permissions` | list_registers, read_sensor_value, write_plc_register |
| `entitled_tools` | list_registers, read_sensor_value, write_plc_register |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `nbf` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795828045 (2026-11-28 01:07:25 UTC) |
| `jti` | jti_2ea3031956664e7eb32e50f6148a1167 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**Exchanged token τ′ accepted by the MCP Server (correlation id cor_bc29c780f7e4)**

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-mcp:8090/mcp |
| `client_id` | mcp-gateway |
| `scope` | ot:line3:write |
| `tool_permissions` | write_plc_register |
| `act` | `{"sub": "mcp-gateway", "act": {"sub": "ops-agent"}}` |
| `cnf` | x5t#S256 = 9Yn7keHbA2C1CtRh5XGw4rgjqr6jnN-CzEowRN-eoS8 (mcp-gateway certificate) |
| `auth_time` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `iat` | 1795827925 (2026-11-28 01:05:25 UTC) |
| `exp` | 1795827985 (2026-11-28 01:06:25 UTC) |
| `jti` | jti_0a2e1c3e85a14bb4a027e9044932a33f |
| `subject_token_jti` | jti_2ea3031956664e7eb32e50f6148a1167 |
| `authorization_details` | `[{"type": "urn:line3:mcp:tool-call", "tool": "write_plc_register"}]` |
