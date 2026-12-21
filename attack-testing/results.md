# Attack Testing Results

| Attack | SafeLine Classification | Result |
|---|---|---|
| SQL Injection | SQL Inj | Blocked |
| Cross-Site Scripting | XSS | Blocked |
| Directory Traversal | File Include | Blocked |

All three test categories returned HTTP 403 Forbidden responses.

SafeLine's event interface recorded all three requests as Blocked.

Source IP observed: 127.0.0.1
Source classification: LAN IP

A repeated directory traversal request was not counted as a separate attack category.

Testing was conducted against the locally controlled application only.

## Legitimate Traffic Validation

**Test:** Normal HTTP GET request  
**Target:** http://safeline-lab.test/  
**Expected result:** Request allowed and application content returned.  
**Observed result:** HTTP 200 OK  
**Status:** PASS

The request successfully passed through the SafeLine WAF and reached
the protected Python test application. The application returned its
expected HTML response.

This confirms that legitimate HTTP traffic is permitted while the
previously tested malicious requests were blocked.

**Test date:** 21 December 2026
