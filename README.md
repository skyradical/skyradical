# Hi

I build **CleanMail** — an [email verification API](https://cleanmail.dev) for developers.

It answers one question: is this address deliverable? It looks up the domain's mail
exchangers and opens an SMTP connection to read the reply code. **It never sends an email
to the mailbox** — it connects and listens.

- **76** disposable domains, **49** role prefixes, **50** free providers, **8** known spam traps
- Risk score from 0 to 100
- Free plan: 50 verifications/day, no credit card, the key comes back with the signup response
- OpenAPI 3.1 description, Postman collection, and a typed SDK with zero runtime dependencies

```
npm install cleanmail-sdk
```

| | |
|---|---|
| API | https://cleanmail.dev |
| Docs | https://cleanmail.dev/docs.html |
| Free validator (no signup) | https://cleanmail.dev/email-validator.html |
| OpenAPI 3.1 | https://cleanmail.dev/openapi.json |
| Postman collection | https://cleanmail.dev/postman_collection.json |
| SDK + CLI | https://github.com/skyradical/CleanMail-SDK |

The SDK is generated from the published description and contract-tested against the live
service, so it cannot quietly disagree with the API.
