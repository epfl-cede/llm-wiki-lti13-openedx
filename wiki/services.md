# Services

**Summary**: LTI services are direct platform↔tool REST connections (not browser-mediated), protected by OAuth 2.0 bearer tokens.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`, `xblock-lti-consumer-readme.rst`

**Last updated**: 2026-05-21

---

## Messages vs Services

| | Messages | Services |
|-|----------|----------|
| Mediation | Browser (user agent) | Direct HTTP |
| Auth | JWT id_token | OAuth 2.0 bearer token |
| Direction | Platform → Tool (typically) | Either direction |
| Examples | LTI Launch, Deep Linking | AGS grades, NRPS memberships |

See [[lti-launch-flow]] for messages.

## Service endpoints in messages

Platform does NOT rely on prior knowledge of service URLs. Instead, it includes fully-resolved endpoint URLs in each message as claims. URLs vary per message, always absolute (no templates).

Each service gets its own claim in the JWT. Example (Assignment and Grade Services):

```json
"https://purl.imsglobal.org/spec/lti-ags/claim/endpoint": {
  "lineitems": "https://platform.example.edu/api/lti/2/lineitems/context/42",
  "scope": [
    "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem",
    "https://purl.imsglobal.org/spec/lti-ags/scope/result.readonly",
    "https://purl.imsglobal.org/spec/lti-ags/scope/score"
  ]
}
```

## OAuth 2.0 token flow

Tool requests access token to call services. Uses JWT Profile for OAuth 2.0 Client Credentials Grant.

Token endpoint URL is communicated during tool registration (not per-message).

### Client assertion JWT

`iss` and `sub` MUST both be the OAuth 2.0 `client_id` issued to the tool by the platform.

Tool SHOULD include `deployment_id` in the assertion:

```json
{
  "iss": "f9660dea-d7ac-4d2c-af4c-97d26bd90d96",
  "sub": "f9660dea-d7ac-4d2c-af4c-97d26bd90d96",
  "aud": ["https://www.example.com/lti/auth/token"],
  "iat": "1485907200",
  "exp": "1485907500",
  "jti": "29f90c047a44b2ece73d00a09364d49b",
  "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "07940580-b309-415e-a37c-914d387c1150"
}
```

`deployment_id` in token request is optional per spec, but some platforms require it. Platform SHOULD follow IMS Security Framework section 4.1 if it refuses a token.

See [[deployment-id]] for `deployment_id` details.

## HTTPS requirement

Both messages AND services MUST use HTTPS (TLS). All URLs in messages (service endpoints, image URLs, etc.) must also be HTTPS.

## LTI Advantage services

Major service specs (separate documents):

- **AGS** (Assignment and Grade Services) — grade passback, line items
- **NRPS** (Names and Role Provisioning Services) — course roster
- **Deep Linking** — content item selection

See [[lti-advantage-services]] for Open edX configuration of each.

## Open edX — token endpoint URL

In `lti_consumer` XBlock, the OAuth 2.0 token endpoint exposed to tools:

```
/api/lti_consumer/v1/token/<uuid>/
```

`<uuid>` is the XBlock's config UUID. Provided to tool in Studio preview. Hosted at `LTI_API_BASE` (must be internet-accessible).

## Related pages

- [[lti-launch-flow]]
- [[jwt-claims]]
- [[deployment-id]]
- [[lti-advantage-services]]
- [[lti-consumer-xblock]]
