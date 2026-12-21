# SafeLine WAF Lab Architecture

## Overview

The lab places SafeLine WAF in front of a locally hosted test application. HTTP requests are submitted using the test hostname and inspected by SafeLine before reaching the protected application.

## Architecture Diagram

```mermaid
flowchart TD
    A[Security Tester / Browser / curl]
    B[Local Test Hostname<br/>safeline-lab.test]
    C[SafeLine WAF<br/>Tengine + Detection Engine]
    D[Protected Python Test Application<br/>127.0.0.1:8080]
    E[SafeLine Security Events]
    F[HTTP Response<br/>403 Forbidden]

    A --> B
    B --> C
    C -->|Permitted traffic| D
    C -->|Malicious request blocked| F
    C --> E
    D --> C
    C --> A

cd ~/safeline-waf-security-lab
