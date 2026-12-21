# Security Investigation Report

## Summary
Three web attack categories were tested against the local SafeLine-protected application.

## Findings

### SQL Injection
Classification: SQL Inj
Result: Blocked
HTTP response: 403 Forbidden

### Cross-Site Scripting
Classification: XSS
Result: Blocked
HTTP response: 403 Forbidden
Event time: 2026-12-21 01:27:00

### Directory Traversal
Classification: File Include
Result: Blocked
HTTP response: 403 Forbidden
Event time: 2026-12-21 01:27:34

## Source Analysis
The event interface recorded source IP 127.0.0.1 and classified it as LAN IP. This is expected for the local testing environment.

## Log Analysis
The inspected Tengine output mainly contained service startup messages. The Nginx error log was empty. These were not treated as attack-event evidence.

## Conclusion
SafeLine blocked all three tested attack categories. The results demonstrate basic WAF deployment, attack simulation and security event investigation.

## Recommendations
- Verify active protection rules and routing.
- Test legitimate requests for false positives.
- Review detector update-verification configuration.
- Restrict management interface access.
- Retain screenshots and test evidence.
