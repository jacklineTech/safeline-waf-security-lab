# SafeLine WAF Lab Architecture

## Overview

This lab places SafeLine Web Application Firewall (WAF) in front of a locally hosted Python test application. Requests sent to `safeline-lab.test` are inspected by SafeLine Tengine and its detection engine.

Legitimate requests are forwarded to the application. Malicious requests identified by SafeLine are blocked, and corresponding security events are available in the dashboard.

## Architecture Diagram

```mermaid
flowchart TD
    A["Security Tester / Browser / curl"]
    B["Protected Hostname<br/>safeline-lab.test"]
    C["SafeLine WAF<br/>Tengine + Detection Engine"]
    D["Python Test Application<br/>192.168.0.102:8080"]
    E["SafeLine Security Events"]
    F["HTTP 403 Forbidden<br/>Request Blocked"]
    G["HTTP 200 OK<br/>Application Response"]

    A --> B
    B --> C
    C --> E
    C -->|"Malicious request"| F
    C -->|"Legitimate request"| D
    D --> G
    G --> A
```

## Verified Network Configuration

| Component | Configuration |
|---|---|
| Protected hostname | `safeline-lab.test` |
| WAF proxy | SafeLine Tengine |
| Tengine listener | `0.0.0.0:80` |
| Tengine network mode | Host |
| Application upstream | `192.168.0.102:8080` |
| Upstream name | `backend_1` |
| Management dashboard | `https://127.0.0.1:9443` |

## Traffic Handling

### Legitimate Traffic

1. The tester sends a request to `safeline-lab.test`.
2. SafeLine inspects the incoming request.
3. Permitted traffic is forwarded to the Python application.
4. The application returns an HTTP 200 response.

### Malicious Traffic

1. The tester submits a simulated attack request.
2. SafeLine inspects the request.
3. Identified malicious traffic is blocked.
4. The client receives HTTP 403 Forbidden.
5. A corresponding security event is recorded in the SafeLine dashboard.

## Project Scope

This architecture represents a local lab environment used to demonstrate WAF deployment, request inspection, attack detection, traffic blocking and legitimate request handling.
