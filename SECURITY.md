# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this repository (including accidental credential exposure, injection issues, or unsafe order-execution logic), **please do not open a public issue**.

Instead, report it privately via one of the following:
- GitHub Private Vulnerability Reporting (**Security → Advisories → Report a vulnerability**), once enabled on this repository.
- Direct message on [LinkedIn](https://www.linkedin.com/in/soumik-ghosh-2903b4248/).

## Secret Hygiene

- API keys, exchange secrets, wallet private keys, and `.env` files must **never** be committed to git.
- If a key is ever committed, revoke and rotate it immediately and scrub it from git history.
- Use testnet/paper credentials during development and testing.
