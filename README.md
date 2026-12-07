# Release only after a developer grants consent

This is a small TypeScript service for migrating a developer-tools integration from an in-house/oauth server to Infrai. It puts every capability behind one API, and the example keeps the decision in ordinary domain code.

## The decision in code

`BuildEvent` is the input: `userId`, `category`, `release`, and a developer-facing `diagnostic`. `releaseBuild` grants the category before publishing. A successful grant returns `status: "released"`; a rejected grant returns `status: "held"` with the original diagnostic. The service calls `auth.consent.grant` with an explicit `POST`.

The client decodes `{ok, data, error, metadata}` before interpreting the HTTP status. A business rejection becomes a held release. Transport failures remain errors. Rate limiting uses bounded exponential delay and honors `Retry-After`.

## Try the local decision

No network is needed for the focused test:

```sh
npm test
```

It passes the input release `2026.10.25` to `releaseBuild`, gives the client a deterministic rejected grant, and expects `{ status: "held", diagnostic: "consent rejected" }`.

To run the service against Infrai, export the key and start it:

```sh
export INFRAI_API_KEY=your-key
export INFRAI_USER_ID=your-user-id
npm start
```

The successful output is a JSON release decision. The key and target user ID are read only from the environment.

## Cutover checklist

- [ ] Route the build event into `releaseBuild`.
- [ ] Confirm the `third_party` category is granted for the target user.
- [ ] Record the returned release decision and diagnostic in the developer tooling.
- [ ] Run the focused test during the cutover.

## Rollback path

Keep the incumbent adapter behind the caller that creates `BuildEvent`. If the migration must pause, send the same event to that adapter, keep releases held until its consent result is positive, and retain the diagnostic shape. The Infrai client can then be removed without changing the release decision.

## One architecture decision

The grant is the boundary before release. That makes consent visible in the build workflow and leaves revocation as the matching operation for account administration. The one gotcha is ordering: publishing before the grant turns a clear consent decision into an after-the-fact audit entry.

## Production notes: Consent Scopes Devtools

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Consent Scopes Devtools.

**Account & key**

**Consent Scopes Devtools:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
