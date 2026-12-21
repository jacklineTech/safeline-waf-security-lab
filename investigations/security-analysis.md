# Security Investigation Report

## Executive Summary

Four simulated web attack categories were tested against the locally hosted application protected by SafeLine WAF. SafeLine blocked all four categories, returned HTTP 403 responses, and recorded corresponding security events.

Four benign requests were also allowed with HTTP 200 responses.

## Findings

### SQL Injection
- SafeLine classification: SQL Inj
- Result: Blocked
- HTTP response: 403 Forbidden
- Event time: 2026-12-21 01:24:02

### Cross-Site Scripting (XSS)
- SafeLine classification: XSS
- Result: Blocked
- HTTP response: 403 Forbidden
- Event time: 2026-12-21 01:27:00

### Directory Traversal
- SafeLine classification: File Include
- Result: Blocked
- HTTP response: 403 Forbidden
- Event time: 2026-12-21 01:27:34

### Command Injection
- SafeLine classification: Cmd Inj
- Result: Blocked
- HTTP response: 403 Forbidden
- Event time: 2026-12-21 02:47:52

The timestamps are as displayed in the SafeLine event interface. The directory traversal request appeared more than once; it is counted as one unique attack category.

## Legitimate Traffic Validation

Four benign requests were tested and returned HTTP 200 OK:

- Normal HTTP GET request.
- Harmless search text.
- URL-encoded special characters.
- Search text containing an apostrophe.

No false positives were observed in these four benign requests. This is a limited test sample.

## Source Analysis

The SafeLine event interface recorded source IP `127.0.0.1` and identified it as a LAN IP. This is expected because the test requests were generated locally from the same machine hosting the lab.

## Log Analysis

The inspected Tengine container output mainly contained service startup messages. The Nginx error log was empty during inspection.

These outputs were not treated as evidence of attack detection. The SafeLine security event interface was used to verify attack classifications and blocking outcomes.

## Conclusion

The lab demonstrated SafeLine deployment in front of a local test application, blocking of four simulated attack categories, and allowance of four benign requests.

The results provide practical evidence of WAF traffic inspection and security event investigation within this controlled environment.

## Limitations

- Testing covered a small set of representative requests, not every variation of the attack categories.
- The lab is local and does not represent a production deployment.
- The source address reflects local testing and does not demonstrate detection of remote client traffic.
- The results do not establish comprehensive protection or the absence of all false positives.

## Recommendations

- Expand testing with additional safe, controlled payload variations.
- Review SafeLine detection and blocking policies when tuning the lab.
- Restrict access to the management interface.
- Monitor security events and retain screenshots and test records.
- Review detector update-verification configuration before relying on update functionality.
