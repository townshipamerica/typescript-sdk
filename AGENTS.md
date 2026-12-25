# Township America TypeScript SDK

Official TypeScript client for the Township America API (`https://developer.townshipamerica.com`): PLSS and Texas TXSS conversion, plus Energy, Federal Land and Texas parcel reports. Published to npm as `townshipamerica` (ESM and CJS). Requires Node 18+. The public API is documented in `README.md`.

## Commands

```bash
npm ci
npm run build      # tsup, to dist/
npm run dev        # tsup --watch
npm test           # vitest run
npm run typecheck  # tsc --noEmit
```

No lint is configured.

## Verification

Run `npm run typecheck`, `npm test` and `npm run build`. The only workflow is publish, so no CI runs on pull requests.

## Release

Pushing a `v*` tag runs `.github/workflows/publish.yml`: build, type check, test, a check that the tag matches the `version` in `package.json`, then `npm publish` with npm trusted publishing (OIDC, no token secret).

## Rules

- In report array sections, "silent truncation is never allowed" (`src/types.ts`).

## Gotchas (from `.github/workflows/publish.yml`)

- Trusted publishing is tied to this repository and the workflow filename, with no environment. Renaming the file, moving the job to an environment, or publishing from a fork fails until the trusted publisher on npmjs.com is updated.
- Do not add `registry-url` to `setup-node`: it suppresses OIDC and shows up as a 404 from the registry.
- The version is also in the `User-Agent` header in `src/client.ts`, which the tag check does not cover.
