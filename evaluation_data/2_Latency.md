# Appendix B. Latency Benchmarking — Supplementary Evidence

Evaluation run `20261127-190525`. Conventions: tokens are shown as `<T#>` and decoded in the Tokens subsections (signatures not re-verified); passwords, test-hook tokens and the PLC service credential are redacted; transport headers (Accept-Encoding, Connection, User-Agent, Content-Length, Date, Server) are omitted; HTML pages are reduced to their visible text; times are UTC.

## B.0 Test environment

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

## B.1 Measurement setup

| Item | Value |
| --- | --- |
| Request | `tools/call read_sensor_value {"register": "DB12.DBW2"}` |
| Samples per configuration | 1000 |
| Warm-up rounds (discarded) | 50 |
| Order | interleaved round-robin, one call per configuration per round, start position rotated each round |
| Client location | inside the stack's network namespace (loopback), keep-alive connections |
| Wall time | 38.2 s |
| Client platform | Linux-6.10.14-linuxkit-aarch64-with-glibc2.41, Python 3.12.14 |
| Percentiles | linear interpolation |

## B.2 Configurations

| ID | Configuration | Definition |
| --- | --- | --- |
| `plc-direct` | PLC direct, no MCP (OT hop floor) | GET /read/DB12.DBW2 on the PLC simulator with the service credential (plain HTTP). Not an MCP call. |
| `server-bare` | MCP Server, no security (plain HTTP, no token) | MCP Server tools and SDK transport, plain HTTP, no token, no gateway (bench build). |
| `server-direct` | MCP Server alone: mTLS + exchanged-token check (T′) | Deployed MCP Server over mTLS (gateway certificate) with an exchanged token τ′ (aud = MCP Server, cnf = gateway); server-side check T′. |
| `gateway-token` | Gateway L0+L1 + token exchange + MCP Server (no PDP) | Gateway with L0 and L1 (RFC 8705 binding), RFC 8693 exchange and mTLS forward to the deployed MCP Server; no PDP, no L3/L3′/L4 (bench build). |
| `full` | Fully deployed: Gateway L0-L4 + PDP + exchange + MCP Server | Gateway composition mcp_gateway.main.app unchanged (L0-L4, PDP, exchange, forward), bench instance, forwarding to the deployed MCP Server. |
| `deployed` | Deployed gateway container (reference) | The running line3-gateway-1 container (same code as `full`). |
| `pdp-decision` | Component: one PDP decision (OPA, mTLS) | One POST /v1/data/line3/authz/decision to OPA over mTLS from the gateway identity. |
| `as-exchange` | Component: one RFC 8693 token exchange (AS, mTLS) | One RFC 8693 token exchange at the AS /token endpoint over mTLS (tls_client_auth, gateway identity). |

## B.3 Figure

![Fig. B.1. Time per call by configuration](../fig5_latency.png)

Fig. B.1. Bars: median; lines: 99th percentile. Source: `latency/samples.csv`; vector version `fig5_latency.pdf`.

## B.4 Statistics (ms)

| Configuration | n | Errors | Min | p1 | p25 | Median | p75 | p90 | p95 | p99 | Max | Mean ± SD |
| --- | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| `plc-direct` | 1000 | 0 | 0.33 | 0.34 | 0.39 | 0.41 | 0.44 | 0.47 | 0.54 | 0.64 | 1.01 | 0.42 ± 0.06 |
| `server-bare` | 1000 | 0 | 4.33 | 4.38 | 4.51 | 4.60 | 4.96 | 5.87 | 5.96 | 6.22 | 16.73 | 4.88 ± 0.67 |
| `server-direct` | 1000 | 0 | 4.24 | 4.30 | 4.58 | 4.73 | 5.56 | 5.96 | 6.15 | 6.69 | 19.44 | 5.02 ± 0.77 |
| `gateway-token` | 1000 | 0 | 6.54 | 6.71 | 7.00 | 7.17 | 7.78 | 8.53 | 8.79 | 10.22 | 19.96 | 7.48 ± 0.89 |
| `full` | 1000 | 0 | 7.32 | 7.46 | 7.83 | 8.01 | 8.82 | 9.32 | 9.70 | 10.77 | 15.03 | 8.32 ± 0.77 |
| `deployed` | 1000 | 0 | 7.34 | 7.48 | 7.87 | 8.11 | 9.00 | 9.56 | 9.96 | 11.22 | 23.80 | 8.47 ± 1.01 |
| `pdp-decision` | 1000 | 0 | 0.41 | 0.43 | 0.48 | 0.50 | 0.54 | 0.62 | 0.70 | 1.90 | 2.55 | 0.55 ± 0.22 |
| `as-exchange` | 1000 | 0 | 0.95 | 0.97 | 1.05 | 1.09 | 1.14 | 1.20 | 1.27 | 1.52 | 1.94 | 1.11 ± 0.10 |

## B.5 Overhead

Relative to `server-bare` (difference of medians and of 99th percentiles, ms).

| Configuration | Δ median | Δ p99 |
| --- | --: | --: |
| `server-direct` | +0.13 | +0.48 |
| `gateway-token` | +2.57 | +4.00 |
| `full` | +3.41 | +4.55 |
| `deployed` | +3.51 | +5.00 |

| Layer | Δ median | Δ p99 | Computed as |
| --- | --: | --: | --- |
| MCP Server check T′ + mTLS | +0.13 | +0.48 | server-direct − server-bare |
| Gateway L0 + L1 + RFC 8693 exchange + mTLS forward | +2.44 | +3.53 | gateway-token − server-direct |
| PDP decision + L3/L3′/L4 | +0.85 | +0.55 | full − gateway-token |
| Total | +3.41 | +4.55 | full − server-bare |

## B.6 Raw data

| Item | Value |
| --- | --- |
| Samples | `latency/samples.csv` (8000 rows) |
| SHA-256 | `259153e4836addfb09e6bbb19ed6ec3105365c9da7e76bd065219cdbd14281d4` |
| Statistics | `latency/latency.json` |
| Bench server logs | `latency/bench_*.log` |

## B.7 Token acquisition and sample request per configuration

### B.7.1 Tokens

**T1 — Client access token τ (audience = MCP Gateway)**

First seen: B.7, exchange 5 (response body `access_token`); 1061 characters; SHA-256 prefix `124fd99a5c`. Signature not verified by the renderer.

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
| `iat` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `nbf` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `auth_time` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `exp` | 1795828529 (2026-11-28 01:15:29 UTC) |
| `jti` | jti_289899e8e06f41b6beaf6f8bd83872ca |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T2 — Exchanged token τ′ (RFC 8693, audience = MCP Server) — minted by the evaluator with the AS signing key**

First seen: B.7, exchange 9 (Authorization header); 985 characters; SHA-256 prefix `1b9d3360f2`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-mcp:8090/mcp |
| `client_id` | mcp-gateway |
| `scope` | ot:line3:read |
| `roles` | operator, ot-engineer |
| `tool_permissions` | read_sensor_value |
| `act` | `{"sub": "mcp-gateway", "act": {"sub": "ops-agent"}}` |
| `auth_time` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `iat` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `nbf` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `exp` | 1795831529 (2026-11-28 02:05:29 UTC) |
| `jti` | jti_eval_ffabafd4aea5 |
| `cnf` | x5t#S256 = 9Yn7keHbA2C1CtRh5XGw4rgjqr6jnN-CzEowRN-eoS8 (mcp-gateway certificate) |

**T3 — Exchanged token τ′ (RFC 8693, audience = MCP Server)**

First seen: B.7, exchange 14 (response body `access_token`); 1201 characters; SHA-256 prefix `96dfe2da66`. Signature not verified by the renderer.

Header: `{"alg": "RS256", "kid": "demo-key-1", "typ": "at+jwt"}`

| Claim | Value |
| --- | --- |
| `iss` | https://authz-server:9000 |
| `sub` | bob |
| `aud` | https://line3-mcp:8090/mcp |
| `client_id` | mcp-gateway |
| `scope` | ot:line3:read |
| `roles` | operator, ot-engineer |
| `tool_permissions` | read_sensor_value |
| `act` | `{"sub": "mcp-gateway", "act": {"sub": "ops-agent"}}` |
| `auth_time` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `iat` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `nbf` | 1795827929 (2026-11-28 01:05:29 UTC) |
| `exp` | 1795827989 (2026-11-28 01:06:29 UTC) |
| `jti` | jti_b6eafa3dc8c640a38a6780e81d3d9c2b |
| `subject_token_jti` | jti_289899e8e06f41b6beaf6f8bd83872ca |
| `cnf` | x5t#S256 = 9Yn7keHbA2C1CtRh5XGw4rgjqr6jnN-CzEowRN-eoS8 (mcp-gateway certificate) |
| `authorization_details` | `[{"type": "urn:line3:mcp:tool-call", "tool": "read_sensor_value"}]` |

### B.7.2 HTTP exchanges

**B.7.2.1 user agent opens the authorization request** — 6.3 ms

Request:

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=DUh4ZExc2zI7YOmiWDN7EZ755Xy3_2fIij-x8tM8eWg&code_challenge_method=S256&scope=ot%3Aline3%3Aread&state=st_fd488051d623&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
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

**B.7.2.2 bob signs in** — 2.1 ms

Request:

```http
POST /login HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

sid=sid_228e6b8f2bfd4634a61dc0c90f62b3d8&username=bob&password=****
```

Response:

```http
HTTP/1.1 303 See Other
location: /consent?sid=sid_228e6b8f2bfd4634a61dc0c90f62b3d8
set-cookie: as_session=sess_2f14331…; HttpOnly; Max-Age=1800; Path=/; SameSite=lax
```

**B.7.2.3 consent screen shown to the human** — 1.4 ms

Request:

```http
GET /consent?sid=sid_228e6b8f2bfd4634a61dc0c90f62b3d8 HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_2f14331…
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

**B.7.2.4 bob clicks Allow on the consent screen** — 1.4 ms

Request:

```http
POST /authorize/decision HTTP/1.1
Host: authz-server:9000
Accept: */*
Cookie: as_session=sess_2f14331…
Content-Type: application/x-www-form-urlencoded

sid=sid_228e6b8f2bfd4634a61dc0c90f62b3d8&decision=approve
```

Response:

```http
HTTP/1.1 302 Found
location: http://ai-agent:8765/callback?code=code_97f5d12105164fb3875c2ebed88d39b1&state=st_fd488051d623&iss=https%3A%2F%2Fauthz-server%3A9000
```

**B.7.2.5 token request (authorization_code + PKCE verifier)** — 4.0 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=code_97f5d12105164fb3875c2ebed88d39b1&redirect_uri=http://ai-agent:8765/callback&client_id=ops-agent&code_verifier=gprwhij3zJvVczumSBjUUdyEd5NC929RIyEjFfhSYoZ48fIPAKts0kdieZbXwULE&resource=https://line3-gateway:8080/mcp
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

**B.7.2.6 tools/list (schemas, for mirror headers)** — 10.3 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 1,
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
mcp-correlation-id: cor_81bda696e44a

{
  "jsonrpc": "2.0",
  "id": 1,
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

**B.7.2.7 plc-direct: PLC read** — 0.8 ms

Request:

```http
GET /read/DB12.DBW2 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW2",
  "value": 137,
  "read_at": 1795827929.329706
}
```

**B.7.2.8 server-bare: request** — 12.2 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-mcp:8091
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW2
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 1,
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

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827929.341489\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827929.341489
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

**B.7.2.9 server-direct: request** — 7.2 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-mcp:8090
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW2
Authorization: Bearer <T2>

{
  "jsonrpc": "2.0",
  "id": 1,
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
mcp-correlation-id: cor_a5d9569c608c

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827929.350057\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827929.350057
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      }
    }
  }
}
```

**B.7.2.10 gateway-token: request** — 26.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8092
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW2
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 1,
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
mcp-correlation-id: cor_9978c8f90a6a

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827929.377207\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827929.377207
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "none",
      "ot.line3/correlationId": "cor_9978c8f90a6a"
    }
  }
}
```

**B.7.2.11 full: request** — 25.4 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8093
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: read_sensor_value
Mcp-Param-Register: DB12.DBW2
Authorization: Bearer <T1>

{
  "jsonrpc": "2.0",
  "id": 1,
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
mcp-correlation-id: cor_acab66630008

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827929.4036784\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827929.4036784
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_acab66630008"
    }
  }
}
```

**B.7.2.12 deployed: request** — 11.6 ms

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
  "id": 1,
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
mcp-correlation-id: cor_74ffca4806e5

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW2\",\n  \"value\": 137,\n  \"read_at\": 1795827929.4166534\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW2",
      "value": 137,
      "read_at": 1795827929.4166534
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_74ffca4806e5"
    }
  }
}
```

**B.7.2.13 pdp-decision: request** — 1.5 ms

Request:

```http
POST /v1/data/line3/authz/decision HTTP/1.1
Host: line3-opa:8181
Accept: */*
Content-Type: application/json

{
  "input": {
    "subject": "bob",
    "roles": [
      "operator",
      "ot-engineer"
    ],
    "scopes": [
      "ot:line3:read"
    ],
    "tool_permissions": [
      "list_registers",
      "read_sensor_value"
    ],
    "entitled_tools": [
      "list_registers",
      "read_sensor_value",
      "write_plc_register"
    ],
    "client_id": "ops-agent",
    "resource": "https://line3-gateway:8080/mcp",
    "grant": {
      "jti": "jti_bench",
      "auth_time": 1795827929,
      "age_seconds": 1,
      "certificate_bound": true
    },
    "tool": "read_sensor_value",
    "arguments": {
      "register": "DB12.DBW2"
    },
    "context": {
      "now": 1795827929,
      "correlation_id": "cor_bench"
    }
  }
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json
vary: Accept-Encoding

{
  "decision_id": "d8f22a6d-afe1-4b6c-a309-7431b89722aa",
  "result": {
    "allow": true,
    "kind": "policy",
    "obligations": {
      "max_age": 120,
      "requires_fresh_authorization": false
    },
    "policy_version": "line3-1f3fe8338413",
    "reason": "permitted"
  }
}
```

**B.7.2.14 as-exchange: token exchange** — 2.2 ms

Request:

```http
POST /token HTTP/1.1
Host: authz-server:9000
Accept: */*
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange&client_id=mcp-gateway&subject_token=<T1>&subject_token_type=urn:ietf:params:oauth:token-type:access_token&resource=https://line3-mcp:8090/mcp&scope=ot:line3:read&authorization_details=[{"type": "urn:line3:mcp:tool-call", "tool": "read_sensor_value"}]
```

Response:

```http
HTTP/1.1 200 OK
cache-control: no-store
content-type: application/json

{
  "access_token": "<T3>",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 60,
  "scope": "ot:line3:read"
}
```
