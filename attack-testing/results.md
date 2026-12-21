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

## Command Injection Test

**Test:** Command injection pattern
**Request:** GET /?cmd=%3Bcat%20%2Fetc%2Fpasswd
**Expected result:** Malicious request detected and blocked.
**HTTP response:** 403 Forbidden
**SafeLine classification:** Cmd Inj
**SafeLine action:** Blocked
**Source IP:** 127.0.0.1
**Test date:** 21 December 2026
**Status:** PASS

SafeLine identified the request as Command Injection (Cmd Inj)
and recorded it as Blocked in the security logs.

The request was used only as a detection test against the
authorized local lab environment.

## False-Positive Validation

Three additional benign search requests were tested:

| Test input | HTTP response | Result |
|---|---|---|
| hello world 123 | 200 OK | Allowed |
| URL-encoded special characters (&, =, +) | 200 OK | Allowed |
| Jackie's computer | 200 OK | Allowed |

All three requests passed through SafeLine without being blocked.
No false positives were observed in these tests.

**Test date:** 21 December 2026
