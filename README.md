# SafeLine Web Application Firewall Security Lab

## Project Overview

This project demonstrates the deployment, configuration, testing and security investigation of SafeLine Web Application Firewall (WAF) in a controlled local environment.

The lab uses a locally hosted test application to examine how a WAF identifies and blocks common web application attacks.

## Objectives

- Deploy SafeLine WAF using Docker.
- Configure a protected local web application.
- Simulate common web application attacks in an authorised environment.
- Observe WAF detection and blocking decisions.
- Analyse security events and document findings.
- Maintain reproducible technical documentation and evidence.

## Lab Environment

| Component | Version / Configuration |
|---|---|
| Operating system | Kali Linux Rolling 2026.3 |
| WAF | SafeLine 9.4.7 |
| Container engine | Docker 28.5.2 |
| Docker Compose | 2.40.3-3 |
| Test application | Local Python HTTP application |
| Test hostname | safeline-lab.test |
| Application port | 8080 |
| SafeLine management port | 9443 |
| Tengine listener | 65443 |

## Architecture

See [Architecture Documentation](architecture/architecture.md).

## Security Testing

The following attack categories were tested:

| Attack category | Observed SafeLine result |
|---|---|
| SQL Injection | Blocked |
| Cross-Site Scripting (XSS) | Blocked |
| Directory Traversal / File Include | Blocked |

The tests returned HTTP 403 responses. SafeLine's attack event interface also recorded the corresponding blocked requests.

See [Test Results](attack-testing/results.md).

## Project Structure

- `architecture/` - Lab architecture and traffic flow.
- `documentation/` - Installation and configuration notes.
- `attack-testing/` - Test cases and results.
- `investigations/` - Security event analysis.
- `screenshots/` - Genuine screenshots collected during testing.

## Scope and Safety

All testing is conducted against a locally controlled application. No third-party systems are targeted.

## Limitations

This is a local demonstration environment, not a production deployment. Results demonstrate the observed behaviour of the tested requests and do not establish protection against every web attack.

## Author

Jackline Maina
Cybersecurity Portfolio Project
