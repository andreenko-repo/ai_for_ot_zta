# Zero-Trust ISA/IEC 62443 Compliant AI Agent Architecture in Segmented OT Environment

**Author:** Anton Andreenko, Member, IEEE

## Overview

This repository contains the high-resolution architectural figures and experimental evaluation data for the paper **"Zero-Trust ISA/IEC 62443 Compliant AI Agent Architecture in Segmented OT Environment."**

The integration of autonomous Artificial Intelligence (AI) Agents into Industrial Control Systems (ICS) via the Model Context Protocol (MCP) introduces critical cybersecurity and physical safety risks, including indirect prompt injection, tool poisoning, unauthorized tool execution, and logic hallucinations. To address these threats, this work proposes a distributed Zero-Trust Architecture (ZTA) aligned with ISA/IEC 62443 Zones and Conduits requirements. The framework physically and logically isolates the Level 3 AI Core from Level 2 and Level 3 Operational Technology (OT) systems, enforcing a multi-layer validation pipeline that combines stateless OAuth 2.1 with PKCE, mutual TLS (TLS 1.3) with RFC 8705 certificate-bound tokens, per-call RFC 8693 token exchange, SHA-256 pinned tool manifests, time-boxed Human-in-the-Loop (HITL) step-up approval, and decoupled Policy Decision Point (PDP) and Policy Enforcement Point (PEP) gateways.

---

## Experimental Evaluation Data

The proof-of-concept (PoC) reference system was evaluated across four core areas. Detailed test results and recorded HTTP/1.1 and JSON-RPC 2.0 wire transcripts are provided in the [`evaluation_data/`](./evaluation_data/) directory:

* **[1. Normal Operational Workflows (`1_Normal_Workflow.md`)](./evaluation_data/1_Normal_Workflow.md)** — Verification of baseline operations (W1–W7), including dynamic resource discovery, OAuth 2.1 PKCE sign-in, hidden resource enumeration, PLC register read/write operations with step-up human consent, action-based idempotency retries, and RFC 8693 delegation chain verification.
* **[2. Latency Benchmarking (`2_Latency.md`)](./evaluation_data/2_Latency.md)** — Layer-by-layer round-trip latency measurements across 1,000 requests per configuration, demonstrating a typical (median) end-to-end latency of `7.8 ms` (`10.5 ms` at the 99th percentile) and a total Zero-Trust security overhead of `+3.2 ms` over an unsecured MCP server.
* **[3. Security and Attack Resilience (`3_Attack_Resilience.md`)](./evaluation_data/3_Attack_Resilience.md)** — Empirical evaluation against 14 cyber-attack scenarios (A1–A14)—covering missing/expired/stolen credentials, cross-audience and request replay, unauthorized tool enumeration, parameter boundary violations, header-body desynchronization, rogue CA certificates, gateway bypass, unauthorized token exchange, indirect prompt injection, and server-side tool poisoning—plus the open-window prompt-injection boundary scenario (A10r).
* **[4. Fault Tolerance Evaluation (`4_Fault_Tolerance.md`)](./evaluation_data/4_Fault_Tolerance.md)** — Fail-closed verification under four component outage modes (F1: PDP Down, F2: PDP Hung, F3: IdP/Authorization Server Down, and F4: Downstream MCP Server Down), confirming immediate fail-safe denial of AI requests with zero disruption to native OT communication.

---

## Architecture Figures and Diagrams

High-resolution color versions of the figures from the manuscript are located in the [`figures/`](./figures/) directory:

* **[Fig. 1 — Conceptual Design (`fig_1.png`)](./figures/fig_1.png)**  
  Conceptual design of the distributed AI-in-OT architecture segmented across ISA/IEC 62443 Level 3 and Level 2.
* **[Fig. 2 — Proposed ISA/IEC 62443 Zones and Conduits Architecture (`fig_2.png`)](./figures/fig_2.png)**  
  Zero-Trust, ISA/IEC 62443-aligned architecture segmented into Level 3 and Level 2 security zones and controlled conduits (C1–C9).
* **[Fig. 3 — Structural Model of ZTA (`fig_3.png`)](./figures/fig_3.png)**  
  Separation of the Control Plane (PDP, Local IdP, Local CA) and Data Plane (AI Core, MCP Gateway/PEP, MCP Server, and OT Asset).
* **[Fig. 4 — Round-Trip Latency Distribution (`fig_5.png`)](./figures/fig_5.png)**  
  Round-trip latency per `tools/call` across incremental security configurations and isolated Control Plane operations (median and 99th percentile over 1,000 calls per row).
* **[Appendix 1 — Stateless OAuth 2.1 and MCP Workflow (`appendix_1.png`)](./figures/appendix_1.png)**  
  End-to-end sequence diagram illustrating the four phases of the stateless OAuth 2.1 and MCP (`2026-07-28`) discovery, authentication, token exchange, and execution lifecycle.