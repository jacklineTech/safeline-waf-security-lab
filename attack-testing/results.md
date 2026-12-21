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
