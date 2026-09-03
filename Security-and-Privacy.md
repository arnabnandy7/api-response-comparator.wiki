# Security and Privacy

## Web request model

Manual JSON is parsed in the browser. URL and cURL comparisons explicitly send
structured requests through `/api/proxy`; the proxy does not store comparison
payloads.

```text
GET  /api/proxy?url=https://api.example.com/data
POST /api/proxy  { url, method?, headers?, body? }
```

## Proxy controls

- HTTPS only; URL credentials and custom ports are rejected.
- Direct IPs, localhost, and non-public DNS results are rejected.
- Connections use validated DNS results; every redirect is revalidated.
- At most five redirects are followed. Authorization and cookies are removed
  across origins.
- Methods are limited to `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `HEAD`.
- Routing-sensitive and hop-by-hop headers are stripped.
- Request bodies are limited to 1 MB and responses to 50 MB.
- Requests time out after 30 seconds; returned responses use `no-store`.

These controls reduce SSRF risk; they do not make the proxy an authentication
vault. Avoid production secrets in an untrusted deployment.

## cURL and extensions

cURL is parsed without starting a shell. Shell operators, unsupported flags,
multiple URLs, and file bodies are rejected.

Extensions send HTTPS requests directly from the browser, not through the web
proxy. They store drafts and UI preferences in local extension storage,
potentially including JSON, file contents, URLs, cURL, ignore rules, search,
view/input modes, and theme.

## Privacy and deployment

The project states that it has no analytics, advertising, tracking, remote
logging, or accounts, and that the proxy does not store payloads. See the
[privacy policy](https://github.com/arnabnandy7/api-response-comparator/blob/main/PRIVACY.md)
for authoritative wording.

- Serve deployments over HTTPS and restrict access around sensitive APIs.
- Keep dependencies and security overrides current.
- Treat exported files as sensitive when source responses are sensitive.
- Do not weaken proxy validation or limits without tests and security review.
- Report vulnerabilities privately when the repository offers a security
  channel; never put secrets in a public issue.

