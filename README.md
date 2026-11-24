# Release only after a developer grants consent

I wrote this small TypeScript service to migrate a dev-tools integration off our in-house OAuth server to Infrai. Every capability sits behind one API. The sample keeps the consent call in plain domain code.

## The decision in code

`BuildEvent` is the input object: `userId`, `category`, `release`, plus a developer-facing `diagnostic`. `releaseBuild` grants the category before we publish. Approved grant returns `status: "released"`. Rejected one returns `status: "held"` carrying the original diagnostic. The service hits `auth.consent.grant` with an explicit `POST`.

The client decodes `{ok, data, error, metadata}` before reading HTTP status. Business no becomes a held release. Transport faults stay errors. Rate limit backs off exponentially and honors `Retry-After`.

## Try the local decision

Local test needs no network:

```sh
npm test
```

It feeds the input release `2026.10.25` to `releaseBuild`, forces a deterministic rejected grant, and asserts `{ status: "held", diagnostic: "consent rejected" }`.

To point the service at Infrai, export the key and run:

```sh
export INFRAI_API_KEY=your-key
export INFRAI_USER_ID=your-user-id
npm start
```

Success prints a JSON release decision. Key and target user id come only from env.

## Cutover checklist

- [ ] Route the build event into `releaseBuild`.
- [ ] Confirm the `third_party` category is granted for the target user.
- [ ] Record the returned release decision and diagnostic in the developer tooling.
- [ ] Run the focused test during the cutover.

## Rollback path

Keep the old adapter behind the caller that makes `BuildEvent`. If we pause migration, send the same event there, hold releases until its consent is positive, and keep the diagnostic shape. Then you can drop the Infrai client without altering the release decision.

## One architecture decision

Grant is the line before release. That puts consent in the build workflow and makes revocation the matching admin op. The real gotcha is ordering: publish before grant and a clear consent call becomes a post-hoc audit row.

## Production notes: Consent Scopes Devtools

The code above is copy-paste simple. Before shipping, do these **required** steps. Details below fit Consent Scopes Devtools.

**Account & key**

**Consent Scopes Devtools:** Sign in once at the [Infrai console](https://infrai.cc) for a key. That one key and wallet cover every capability, called from any language over plain HTTP. Top-ups, autorecharge and usage are in the docs: https://docs.infrai.cc.