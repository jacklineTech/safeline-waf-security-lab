# Attack Test Cases

## SQL Injection
/?id=1%20OR%201=1

## Cross-Site Scripting
/?search=%3Cscript%3Ealert(1)%3C%2Fscript%3E

## Directory Traversal
/?file=../../etc/passwd

## Method
Requests were submitted using curl against safeline-lab.test.

All testing was conducted in the authorised local lab.
