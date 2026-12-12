# Security Policy

## Supported Versions

Security fixes are released for the latest 2.x version only.

| Version | Supported |
| ------- | --------- |
| 2.3.x   | yes       |
| < 2.3   | no        |

Eve validates documents with [Cerberus](https://github.com/pyeve/cerberus).
Vulnerabilities in Cerberus itself should be reported to the
[Cerberus repository](https://github.com/pyeve/cerberus/security).

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues,
discussions or pull requests.

Report them privately through GitHub instead: open the
[Security tab](https://github.com/pyeve/eve/security) of this repository and
click **Report a vulnerability**. If you cannot use GitHub, email
pyeve at nicolaiarocci dot com.

Please include:

- the affected version(s);
- a description of the issue and its impact;
- a minimal proof of concept to reproduce it.

## What to Expect

Eve is maintained by volunteers in their spare time. We aim to acknowledge a
report within a week and to keep you informed while we work on a fix. Once a
fix is released we publish a GitHub Security Advisory, request a CVE where
appropriate, and credit you unless you prefer to remain anonymous. Please keep
the issue private until the advisory is published.
