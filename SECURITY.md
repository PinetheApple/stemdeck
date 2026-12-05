# Security Policy

## Supported versions

This fork publishes no releases. Security fixes land on `main`; update your checkout or rebuild your Docker image to get them.

## Reporting a vulnerability

Please report security issues privately, not in a public issue with the details. Open an [issue](https://github.com/PinetheApple/stemdeck/issues) titled "Security contact request" that says only that you have a report, and the maintainer will arrange a private channel for the details.

Include where you can:

- The commit you tested and your operating system
- Steps to reproduce
- Impact (what an attacker could do)
- Any relevant logs or proof of concept

Reports are acknowledged on a best-effort basis. Reporters are credited unless they prefer not to be named.

## Scope and threat model

StemDeck is local-first and single-user by design: it runs on your own machine,
has no authentication, and is same-origin only. Reports that it "has no login"
or "no per-user access control" describe intended behavior, not vulnerabilities.
The desktop backend listens on `127.0.0.1` only while network access is off,
and on every interface once it is on. A server (Docker, `run.sh`) listens on
every interface and refuses other devices itself while network access is off;
see [Who can reach StemDeck](docs/configuration.md#who-can-reach-stemdeck).

We are most interested in reports about:

- Malicious media files or URLs (SSRF, command or argument injection)
- Cross-site scripting (XSS) or Content-Security-Policy bypass
- Path traversal in the backend file APIs
- Integrity of downloaded binaries (FFmpeg, models)

## Good-faith research

We will not pursue action against good-faith security research that respects
user privacy and avoids data destruction or service disruption.
