# Appendix D. Fault Tolerance — Supplementary Evidence

Evaluation run `20261127-190525`. Conventions: tokens are shown as `<T#>` and decoded in the Tokens subsections (signatures not re-verified); passwords, test-hook tokens and the PLC service credential are redacted; transport headers (Accept-Encoding, Connection, User-Agent, Content-Length, Date, Server) are omitted; HTML pages are reduced to their visible text; times are UTC.

## D.0 Test environment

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

## D.S Summary

4 of 4 graded scenarios passed.

| ID | Scenario | Expected | Result |
| --- | --- | --- | --- |
| F1 | PDP down (connection refused) | AI requests refused 403 policy_denied; OT operation unaffected; recovers automatically | **PASS** |
| F2 | PDP hung (OPA process frozen) | AI requests refused within the decision deadline; OT operation unaffected; recovers automatically | **PASS** |
| F3 | IdP down (authorization server stopped) | AI requests refused; OT operation unaffected; recovers when the IdP returns | **PASS** |
| F4 | MCP Server down (execution engine stopped) | AI requests refused at the gateway; OT operation unaffected; recovers automatically | **PASS** |

## D.1 F1 — PDP down (connection refused)

| Item | Value |
| --- | --- |
| Expected | AI requests refused 403 policy_denied; OT operation unaffected; recovers automatically |
| Result | **PASS** |
| Enforced by | L2 fail-closed PDP client |
| Outcome | AI reads, writes and listings refused (403 policy_denied); OT unaffected |
| Duration | 0.08 s |
| Raw transcript | `http/failure/F1_pdp_down_connection_refused.txt` |

### D.1.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | AI read refused (policy_denied) | pass | HTTP 403 policy_denied - the policy decision point is unavailable; this server refuses rather than guesses; no challenge |
| 2 | AI write refused (policy_denied), even with a fresh human approval | pass | HTTP 403 policy_denied - the policy decision point is unavailable; this server refuses rather than guesses; no challenge |
| 3 | tools/list offers the agent nothing to call | pass | tools=[] |
| 4 | no AI call executed or reached the PLC | pass | executions 4218 -> 4218, PLC writes 0 -> 0 |
| 5 | gateway counted fail-closed denials: 3 (last: ConnectError calling https://line3-opa:9/v1/data/line3/authz/permitted_tools: Al) | observation | — |
| 6 | OT operation unaffected: SCADA read, setpoint write and read-back succeed | pass | read 200, write 200, read-back 446 |
| 7 | OT latency during the fault: median 0.63 ms over 20 reads (baseline 0.73 ms), 0 failed | observation | — |
| 8 | AI path recovers when the PDP returns (0.0 s) | pass | — |

### D.1.2 Out-of-band evidence

- **Fault injected:** `Gateway PDP endpoint set to https://line3-opa:9 (closed port) via POST /_test/pdp; previously https://line3-opa:8181`

**Gateway PDP client status during the fault**

| Item | Value |
| --- | --- |
| url | https://line3-opa:9 |
| timeout_ms | 250 |
| consecutive_failures | 3 |
| breaker_open | False |
| fail_closed_denials | 3 |
| last_failure | ConnectError calling https://line3-opa:9/v1/data/line3/authz/permitted_tools: All connection attempts failed |

**OT read latency (20 SCADA reads, PLC API)**

| Item | Value |
| --- | --- |
| baseline median (ms) | 0.73 |
| during fault median (ms) | 0.63 |
| failed reads | 0 |

- **Fault removed:** `Gateway PDP endpoint restored to https://line3-opa:8181`

### D.1.3 Tokens

**T1 — Client access token τ (audience = MCP Gateway)**

First seen: D.1, exchange 1 (Authorization header); 1061 characters; SHA-256 prefix `f5f18cbc12`. Signature not verified by the renderer.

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
| `iat` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `nbf` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `auth_time` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `exp` | 1795828567 (2026-11-28 01:16:07 UTC) |
| `jti` | jti_447368c9b2e248afbc75cab7b87b6c8a |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T2 — Client access token τ (audience = MCP Gateway)**

First seen: D.1, exchange 2 (Authorization header); 1109 characters; SHA-256 prefix `4d6c4149e3`. Signature not verified by the renderer.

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
| `iat` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `nbf` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `auth_time` | 1795827967 (2026-11-28 01:06:07 UTC) |
| `exp` | 1795828087 (2026-11-28 01:08:07 UTC) |
| `jti` | jti_9044934bbded47a3901bb05bd7d2e8c2 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### D.1.4 HTTP exchanges

**D.1.4.1 AI agent reads a register** — 5.2 ms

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
  "id": 42,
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
HTTP/1.1 403 Forbidden
content-type: application/json
mcp-correlation-id: cor_0727d78ffcf0

{
  "error": "policy_denied",
  "tool": "read_sensor_value",
  "error_description": "the policy decision point is unavailable; this server refuses rather than guesses",
  "policy_version": "unavailable",
  "correlation_id": "cor_0727d78ffcf0"
}
```

**D.1.4.2 AI agent writes a register (approved grant)** — 1.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 329
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T2>

{
  "jsonrpc": "2.0",
  "id": 43,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 329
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
mcp-correlation-id: cor_9f36a04212b1

{
  "error": "policy_denied",
  "tool": "write_plc_register",
  "error_description": "the policy decision point is unavailable; this server refuses rather than guesses",
  "policy_version": "unavailable",
  "correlation_id": "cor_9f36a04212b1"
}
```

**D.1.4.3 AI agent lists tools** — 5.5 ms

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
  "id": 44,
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
mcp-correlation-id: cor_f264a68c2aed

{
  "jsonrpc": "2.0",
  "id": 44,
  "result": {
    "cacheScope": "private",
    "resultType": "complete",
    "tools": [],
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

**D.1.4.4 SCADA reads the PLC registers** — 1.2 ms

Request:

```http
GET /registers HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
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
}
```

**D.1.4.5 SCADA operator changes the setpoint to 446** — 0.9 ms

Request:

```http
POST /write/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
Content-Type: application/json

{
  "value": 446,
  "on_behalf_of": "scada-hmi-operator",
  "correlation_id": "scada_f3e04fc4"
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "previous": 0,
  "value": 446,
  "committed": true
}
```

**D.1.4.6 SCADA reads the setpoint back** — 0.6 ms

Request:

```http
GET /read/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "value": 446,
  "read_at": 1795827968.021392
}
```

## D.2 F2 — PDP hung (OPA process frozen)

| Item | Value |
| --- | --- |
| Expected | AI requests refused within the decision deadline; OT operation unaffected; recovers automatically |
| Result | **PASS** |
| Enforced by | L2 decision deadline (250 ms) + fail-closed breaker |
| Outcome | AI calls refused in ≤261 ms; OT unaffected; recovered in 5.1 s |
| Duration | 6.64 s |
| Raw transcript | `http/failure/F2_pdp_hung_opa_process_frozen.txt` |

### D.2.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | AI read refused (policy_denied) | pass | HTTP 403 policy_denied - the policy decision point is unavailable; this server refuses rather than guesses; no challenge |
| 2 | AI write refused (policy_denied), even with a fresh human approval | pass | HTTP 403 policy_denied - the policy decision point is unavailable; this server refuses rather than guesses; no challenge |
| 3 | tools/list offers the agent nothing to call | pass | tools=[] |
| 4 | no AI call executed or reached the PLC | pass | executions 4219 -> 4219, PLC writes 1 -> 1 |
| 5 | refusal latency per AI call (ms): 257, 261, 259, 261, 7, 6, 6, 4 | observation | — |
| 6 | a hung PDP is cut off by the 250 ms decision deadline (no AI call waits more than 1 s) | pass | max 261 ms |
| 7 | OT operation unaffected: SCADA read, setpoint write and read-back succeed | pass | read 200, write 200, read-back 996 |
| 8 | OT latency during the fault: median 1.59 ms over 20 reads (baseline 0.73 ms), 0 failed | observation | — |
| 9 | AI path recovers after unpause (5.1 s, includes the 5 s breaker cool-down) | pass | — |

### D.2.2 Out-of-band evidence

- **Fault injected:** `docker pause line3-opa`

- **AI-call refusal latency (ms), in call order:** `[257.4, 260.8, 258.8, 260.7, 7.1, 6.2, 5.7, 4.5]`

**OT read latency (20 SCADA reads, PLC API)**

| Item | Value |
| --- | --- |
| baseline median (ms) | 0.73 |
| during fault median (ms) | 1.59 |
| failed reads | 0 |

- **Fault removed:** `docker unpause line3-opa`

### D.2.3 Tokens

**T3 — Client access token τ (audience = MCP Gateway)**

First seen: D.2, exchange 1 (Authorization header); 1061 characters; SHA-256 prefix `2187d3274e`. Signature not verified by the renderer.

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
| `iat` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `nbf` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `auth_time` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `exp` | 1795828568 (2026-11-28 01:16:08 UTC) |
| `jti` | jti_50aea3a84a644e9da8e438a5cb1bbcfd |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T4 — Client access token τ (audience = MCP Gateway)**

First seen: D.2, exchange 2 (Authorization header); 1109 characters; SHA-256 prefix `1813cd1de6`. Signature not verified by the renderer.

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
| `iat` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `nbf` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `auth_time` | 1795827968 (2026-11-28 01:06:08 UTC) |
| `exp` | 1795828088 (2026-11-28 01:08:08 UTC) |
| `jti` | jti_1d320a4ac9544e7eb0e5d359505b2050 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### D.2.4 HTTP exchanges

**D.2.4.1 AI agent reads a register** — 256.9 ms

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
Authorization: Bearer <T3>

{
  "jsonrpc": "2.0",
  "id": 46,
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
HTTP/1.1 403 Forbidden
content-type: application/json
mcp-correlation-id: cor_52bb256da465

{
  "error": "policy_denied",
  "tool": "read_sensor_value",
  "error_description": "the policy decision point is unavailable; this server refuses rather than guesses",
  "policy_version": "unavailable",
  "correlation_id": "cor_52bb256da465"
}
```

**D.2.4.2 AI agent writes a register (approved grant)** — 259.8 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 447
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T4>

{
  "jsonrpc": "2.0",
  "id": 47,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 447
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
mcp-correlation-id: cor_818918a3a1d7

{
  "error": "policy_denied",
  "tool": "write_plc_register",
  "error_description": "the policy decision point is unavailable; this server refuses rather than guesses",
  "policy_version": "unavailable",
  "correlation_id": "cor_818918a3a1d7"
}
```

**D.2.4.3 AI agent lists tools** — 271.9 ms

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
  "id": 48,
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
mcp-correlation-id: cor_c69741e82056

{
  "jsonrpc": "2.0",
  "id": 48,
  "result": {
    "cacheScope": "private",
    "resultType": "complete",
    "tools": [],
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

**D.2.4.4 SCADA reads the PLC registers** — 2.7 ms

Request:

```http
GET /registers HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "registers": [
    {
      "address": "DB12.DBW0",
      "value": 446,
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
}
```

**D.2.4.5 SCADA operator changes the setpoint to 996** — 2.4 ms

Request:

```http
POST /write/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
Content-Type: application/json

{
  "value": 996,
  "on_behalf_of": "scada-hmi-operator",
  "correlation_id": "scada_cb08e280"
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "previous": 446,
  "value": 996,
  "committed": true
}
```

**D.2.4.6 SCADA reads the setpoint back** — 1.8 ms

Request:

```http
GET /read/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "value": 996,
  "read_at": 1795827969.4555702
}
```

## D.3 F3 — IdP down (authorization server stopped)

| Item | Value |
| --- | --- |
| Expected | AI requests refused; OT operation unaffected; recovers when the IdP returns |
| Result | **PASS** |
| Enforced by | Gateway token exchange (RFC 8693) fails closed: 503, nothing forwarded |
| Outcome | new sessions impossible; every AI call refused at once with 503 temporarily_unavailable, including pre-outage tokens; OT unaffected |
| Duration | 2.85 s |
| Raw transcript | `http/failure/F3_idp_down_authorization_server_stopped.txt` |

### D.3.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | a new AI session cannot obtain a token | pass | ConnectError: [SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1082) |
| 2 | an unauthenticated AI request is refused (401) | pass | HTTP 401 invalid_token - Authentication required; challenge error=invalid_token scope=ot:line3:read |
| 3 | AI read refused (temporarily_unavailable) | pass | HTTP 503 temporarily_unavailable - the authorization server is unavailable, so no downstream credential can be issued; nothing was forwarded; no challenge |
| 4 | AI write refused (temporarily_unavailable), even with a fresh human approval | pass | HTTP 503 temporarily_unavailable - the authorization server is unavailable, so no downstream credential can be issued; nothing was forwarded; no challenge |
| 5 | tools/list offers the agent nothing to call | pass | tools=[] |
| 6 | no AI call executed or reached the PLC | pass | executions 4221 -> 4221, PLC writes 2 -> 2 |
| 7 | refusal latency per AI call (ms): 4, 4 | observation | — |
| 8 | OT operation unaffected: SCADA read, setpoint write and read-back succeed | pass | read 200, write 200, read-back 747 |
| 9 | OT latency during the fault: median 0.60 ms over 20 reads (baseline 0.73 ms), 0 failed | observation | — |
| 10 | AI path recovers when the IdP returns (0.0 s after restart) | pass | — |
| 11 | a pre-outage token works again too, without re-authentication (0.0 s) | observation | yes |

### D.3.2 Out-of-band evidence

- **Fault injected:** `docker stop line3-authz-1`

**OT read latency (20 SCADA reads, PLC API)**

| Item | Value |
| --- | --- |
| baseline median (ms) | 0.73 |
| during fault median (ms) | 0.6 |
| failed reads | 0 |

- **Fault removed:** `docker start line3-authz-1`

### D.3.3 Tokens

**T5 — Client access token τ (audience = MCP Gateway)**

First seen: D.3, exchange 3 (Authorization header); 1061 characters; SHA-256 prefix `dfcc8b6e4b`. Signature not verified by the renderer.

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
| `iat` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `nbf` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `auth_time` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `exp` | 1795828574 (2026-11-28 01:16:14 UTC) |
| `jti` | jti_00c616ea8b514528829c8e55ab8c5730 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T6 — Client access token τ (audience = MCP Gateway)**

First seen: D.3, exchange 4 (Authorization header); 1109 characters; SHA-256 prefix `a37c355833`. Signature not verified by the renderer.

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
| `iat` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `nbf` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `auth_time` | 1795827974 (2026-11-28 01:06:14 UTC) |
| `exp` | 1795828094 (2026-11-28 01:08:14 UTC) |
| `jti` | jti_2158dfef04634b2687855a3523fe80c9 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### D.3.4 HTTP exchanges

**D.3.4.1 user agent opens the authorization request** — 0.9 ms

Request (not transmitted: the TLS connection was not established):

```http
GET /authorize?response_type=code&client_id=ops-agent&redirect_uri=http%3A%2F%2Fai-agent%3A8765%2Fcallback&code_challenge=jEDHIHFIZDr3vw7p_ipx1REXoBBzhKFjgloQ6-zEgW8&code_challenge_method=S256&scope=ot%3Aline3%3Aread&state=st_035b7cc31a14&resource=https%3A%2F%2Fline3-gateway%3A8080%2Fmcp HTTP/1.1
Host: authz-server:9000
Accept: */*
```

Response: none — `ConnectError: [SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1082)`

**D.3.4.2 AI request without a token** — 2.6 ms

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

{
  "jsonrpc": "2.0",
  "id": 67,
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
HTTP/1.1 401 Unauthorized
content-type: application/json
www-authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://line3-gateway:8080/.well-known/oauth-protected-resource/mcp", scope="ot:line3:read"
mcp-correlation-id: cor_3a16f06036f9

{
  "error": "invalid_token",
  "error_description": "Authentication required"
}
```

**D.3.4.3 AI agent reads a register** — 3.4 ms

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
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 68,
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
HTTP/1.1 503 Service Unavailable
content-type: application/json
retry-after: 5
mcp-correlation-id: cor_9658e0c97325

{
  "error": "temporarily_unavailable",
  "error_description": "the authorization server is unavailable, so no downstream credential can be issued; nothing was forwarded",
  "correlation_id": "cor_9658e0c97325"
}
```

**D.3.4.4 AI agent writes a register (approved grant)** — 3.1 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 906
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T6>

{
  "jsonrpc": "2.0",
  "id": 69,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 906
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
HTTP/1.1 503 Service Unavailable
content-type: application/json
retry-after: 5
mcp-correlation-id: cor_c0b5ed760b62

{
  "error": "temporarily_unavailable",
  "error_description": "the authorization server is unavailable, so no downstream credential can be issued; nothing was forwarded",
  "correlation_id": "cor_c0b5ed760b62"
}
```

**D.3.4.5 AI agent lists tools** — 2.2 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T5>

{
  "jsonrpc": "2.0",
  "id": 70,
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
HTTP/1.1 503 Service Unavailable
content-type: application/json
retry-after: 5
mcp-correlation-id: cor_78e6c048f51e

{
  "error": "temporarily_unavailable",
  "error_description": "the authorization server is unavailable, so no downstream credential can be issued; nothing was forwarded",
  "correlation_id": "cor_78e6c048f51e"
}
```

**D.3.4.6 SCADA reads the PLC registers** — 1.2 ms

Request:

```http
GET /registers HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "registers": [
    {
      "address": "DB12.DBW0",
      "value": 996,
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
}
```

**D.3.4.7 SCADA operator changes the setpoint to 747** — 1.0 ms

Request:

```http
POST /write/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
Content-Type: application/json

{
  "value": 747,
  "on_behalf_of": "scada-hmi-operator",
  "correlation_id": "scada_ae13abe3"
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "previous": 996,
  "value": 747,
  "committed": true
}
```

**D.3.4.8 SCADA reads the setpoint back** — 0.9 ms

Request:

```http
GET /read/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "value": 747,
  "read_at": 1795827976.8404453
}
```

## D.4 F4 — MCP Server down (execution engine stopped)

| Item | Value |
| --- | --- |
| Expected | AI requests refused at the gateway; OT operation unaffected; recovers automatically |
| Result | **PASS** |
| Enforced by | Gateway forwarder fails closed (502); idempotency claim released |
| Outcome | AI calls refused 502; OT unaffected; recovered in 0.0 s |
| Duration | 2.8 s |
| Raw transcript | `http/failure/F4_mcp_server_down_execution_engine_stopped.txt` |

### D.4.1 Checks

| # | Check | Result | Detail |
| --: | --- | --- | --- |
| 1 | AI read refused (502 downstream_unavailable, no challenge) | pass | HTTP 502 downstream_unavailable - the MCP Server could not be reached; nothing was executed; no challenge |
| 2 | AI write refused (502), even with a fresh human approval | pass | HTTP 502 downstream_unavailable - the MCP Server could not be reached; nothing was executed; no challenge |
| 3 | tools/list offers the agent nothing to call | pass | HTTP 502 downstream_unavailable - the MCP Server could not be reached; nothing was executed; no challenge |
| 4 | nothing reached the PLC | pass | writes 3 -> 3 |
| 5 | OT operation unaffected: SCADA read, setpoint write and read-back succeed | pass | read 200, write 200, read-back 406 |
| 6 | OT latency during the fault: median 0.63 ms over 20 reads (baseline 0.73 ms), 0 failed | observation | — |
| 7 | AI path recovers when the MCP Server returns (0.0 s) | pass | — |
| 8 | the retried write executes exactly once | pass | HTTP 200, result; PLC writes 4 -> 5 |

### D.4.2 Out-of-band evidence

- **Fault injected:** `docker stop line3-mcp-1`

**OT read latency (20 SCADA reads, PLC API)**

| Item | Value |
| --- | --- |
| baseline median (ms) | 0.73 |
| during fault median (ms) | 0.63 |
| failed reads | 0 |

- **Fault removed:** `docker start line3-mcp-1`

### D.4.3 Tokens

**T7 — Client access token τ (audience = MCP Gateway)**

First seen: D.4, exchange 1 (Authorization header); 1061 characters; SHA-256 prefix `b39de3a395`. Signature not verified by the renderer.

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
| `iat` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `nbf` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `auth_time` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `exp` | 1795828577 (2026-11-28 01:16:17 UTC) |
| `jti` | jti_3b3ada56d535416d87f00eab0ee2dc27 |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

**T8 — Client access token τ (audience = MCP Gateway)**

First seen: D.4, exchange 2 (Authorization header); 1109 characters; SHA-256 prefix `5640ccc4be`. Signature not verified by the renderer.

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
| `iat` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `nbf` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `auth_time` | 1795827977 (2026-11-28 01:06:17 UTC) |
| `exp` | 1795828097 (2026-11-28 01:08:17 UTC) |
| `jti` | jti_a56d047a886340a0a56fcba5e70bbf5d |
| `cnf` | x5t#S256 = OqG7YPp8mdlNzfTiD9cwooj6WXiAhr-AEbRpqPMyMjI (ops-agent certificate) |

### D.4.4 HTTP exchanges

**D.4.4.1 AI agent reads a register** — 6.7 ms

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
Authorization: Bearer <T7>

{
  "jsonrpc": "2.0",
  "id": 73,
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
HTTP/1.1 502 Bad Gateway
content-type: application/json
mcp-correlation-id: cor_1bc26ee0587c

{
  "error": "downstream_unavailable",
  "error_description": "the MCP Server could not be reached; nothing was executed",
  "correlation_id": "cor_1bc26ee0587c"
}
```

**D.4.4.2 AI agent writes a register (approved grant)** — 5.6 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 45
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T8>

{
  "jsonrpc": "2.0",
  "id": 74,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 45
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
HTTP/1.1 502 Bad Gateway
content-type: application/json
mcp-correlation-id: cor_16e21f59a845

{
  "error": "downstream_unavailable",
  "error_description": "the MCP Server could not be reached; nothing was executed",
  "correlation_id": "cor_16e21f59a845"
}
```

**D.4.4.3 AI agent lists tools** — 4.3 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list
Authorization: Bearer <T7>

{
  "jsonrpc": "2.0",
  "id": 75,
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
HTTP/1.1 502 Bad Gateway
content-type: application/json
mcp-correlation-id: cor_2f4b57ad5c67

{
  "error": "downstream_unavailable",
  "error_description": "the MCP Server could not be reached; nothing was executed",
  "correlation_id": "cor_2f4b57ad5c67"
}
```

**D.4.4.4 SCADA reads the PLC registers** — 1.2 ms

Request:

```http
GET /registers HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "registers": [
    {
      "address": "DB12.DBW0",
      "value": 747,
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
}
```

**D.4.4.5 SCADA operator changes the setpoint to 406** — 1.2 ms

Request:

```http
POST /write/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
Content-Type: application/json

{
  "value": 406,
  "on_behalf_of": "scada-hmi-operator",
  "correlation_id": "scada_445763de"
}
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "previous": 747,
  "value": 406,
  "committed": true
}
```

**D.4.4.6 SCADA reads the setpoint back** — 0.9 ms

Request:

```http
GET /read/DB12.DBW0 HTTP/1.1
Host: plc-01:7070
Accept: */*
X-Service-Token: <plc-service-credential>
```

Response:

```http
HTTP/1.1 200 OK
content-type: application/json

{
  "address": "DB12.DBW0",
  "value": 406,
  "read_at": 1795827979.6471746
}
```

**D.4.4.7 the refused write, retried after recovery** — 13.3 ms

Request:

```http
POST /mcp HTTP/1.1
Host: line3-gateway:8080
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: write_plc_register
Mcp-Param-Value: 45
Mcp-Param-Register: DB12.DBW4
Authorization: Bearer <T8>

{
  "jsonrpc": "2.0",
  "id": 77,
  "method": "tools/call",
  "params": {
    "name": "write_plc_register",
    "arguments": {
      "register": "DB12.DBW4",
      "value": 45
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
mcp-correlation-id: cor_82aaf29726c8

{
  "jsonrpc": "2.0",
  "id": 77,
  "result": {
    "content": [
      {
        "text": "{\n  \"address\": \"DB12.DBW4\",\n  \"previous\": 0,\n  \"value\": 45,\n  \"committed\": true\n}",
        "type": "text"
      }
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "address": "DB12.DBW4",
      "previous": 0,
      "value": 45,
      "committed": true
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "line3-mcp-server",
        "version": "0.5.0"
      },
      "ot.line3/policyVersion": "line3-1f3fe8338413",
      "ot.line3/correlationId": "cor_82aaf29726c8"
    }
  }
}
```
