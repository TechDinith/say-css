# Publishing Say CSS to npm

A complete, manual walkthrough for `@say-css/core`. Run these steps in the repository root (`C:\my_projects\say-css`).

> **Before anything else:** an npm package scoped as `@say-css/...` can only be published by the npm user or organization that owns the `say-css` scope. Check this first.

---

## 0. One-time setup

### Create or claim the `say-css` scope

1. Sign in at <https://www.npmjs.com>.
2. Click your avatar, then **Add organization**.
3. Name it `say-css`, choose the **Free / public** plan, and create it.
4. Confirm your npm username is a member with publish rights.

If you would rather use your own username, change the package name instead:

```jsonc
// package.json
"name": "@your-username/say-css"
```

Then update the README install commands and CDN URLs to match. An unscoped name (`say-css`) also works if it is still available, but a scope avoids collisions.

### Log in on this machine

```powershell
npm login
npm whoami
```

`npm whoami` must print your username. If it errors with `ENEEDAUTH`, run `npm login` again.

### On Windows: the `npm.ps1` execution-policy error

If PowerShell blocks npm with `npm.ps1 cannot be loaded`, either use the `.cmd` shim for every command:

```powershell
npm.cmd login
npm.cmd publish
```

or allow locally signed scripts once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 2FA

If two-factor authentication is enabled on your account, npm will ask for a one-time password during publish. That is expected. Keep the authenticator handy.

---

## 1. Preflight (do not skip)

### Make sure the working tree is clean

```powershell
git status --short
```

Commit everything you want to ship. `git status --short` should print nothing.

### Rebuild generated files

```powershell
node scripts/gen-utilities.mjs
node scripts/gen-types.mjs
node scripts/build.mjs
```

Expected output from the build:

```text
Built dist/say.css and dist/say.min.css
```

The `prepublishOnly` script runs `scripts/build.mjs` automatically, but regenerating types and utilities explicitly makes sure the diff is intentional.

### Inspect exactly what will be published

```powershell
npm pack --dry-run
```

Check that:

- `dist/say.css` and `dist/say.min.css` are present and current
- `README.md` and `LICENSE` are included
- `src/`, `scripts/`, `plugins/`, and `types/index.d.ts` are included
- `preview.html`, `.git`, and `node_modules` are **not** included

### Test the tarball in a separate folder

This catches missing files before the world sees them.

```powershell
npm pack
mkdir $env:TEMP\say-smoke -Force
cd $env:TEMP\say-smoke
npm init -y
npm install C:\my_projects\say-css\say-css-core-0.1.0.tgz
```

Create a quick `index.html` that links `node_modules/@say-css/core/dist/say.min.css` and open it. If the button, card, and input render correctly, the package is sound. Delete the test folder afterwards.

### Verify version and metadata

```powershell
npm pkg get name version license
```

Expected:

```json
{
  "name": "@say-css/core",
  "version": "0.1.0",
  "license": "MIT"
}
```

The first public release should be `0.1.0`. npm versions are immutable: once published, `0.1.0` can never be reused or overwritten.

---

## 2. Choose the version

Use semantic versioning:

| Change | Command |
| --- | --- |
| Bug fixes, docs, safe tweaks | `npm version patch` |
| New classes or components, no breaking changes | `npm version minor` |
| Renamed or removed classes, changed layer order | `npm version major` |

`npm version` bumps `package.json` and creates a git commit and tag. To skip the tag:

```powershell
npm version 0.1.1 --no-git-tag-version
```

For the very first release, `0.1.0` is already in `package.json`, so you can publish as-is.

---

## 3. Publish

```powershell
npm publish
```

`publishConfig.access` is already set to `"public"` in `package.json`, so this is enough. If you ever remove that field, scoped packages need the flag:

```powershell
npm publish --access public
```

What happens:

1. npm runs `prepublishOnly` (`node scripts/build.mjs`).
2. The tarball is packed from the `files` allowlist.
3. If 2FA is on, npm prompts for an OTP.
4. npm uploads and prints the package URL.

Success looks like:

```text
+ @say-css/core@0.1.0
```

---

## 4. Verify the release

```powershell
npm view @say-css/core version
npm view @say-css/core dist.tarball
npm view @say-css/core dist.unpackedSize
```

Then install it from the registry in a fresh folder (not from your local path):

```powershell
mkdir $env:TEMP\say-registry -Force
cd $env:TEMP\say-registry
npm init -y
npm install @say-css/core
```

Check the CDN copy as well:

```text
https://cdn.jsdelivr.net/npm/@say-css/core@0.1.0/dist/say.min.css
https://unpkg.com/@say-css/core@0.1.0/dist/say.min.css
```

Both should return CSS, not a 404.

Finally, open the package page and confirm the README renders correctly:

```text
https://www.npmjs.com/package/@say-css/core
```

---

## 5. Publishing future versions

The loop is always:

```powershell
git status --short          # must be clean
node scripts/build.mjs      # or : npm run build
npm version patch           # or minor / major
git push --follow-tags
npm publish
```

Never reuse a version. If you published something broken, publish a fix (`0.1.1`) instead of trying to republish `0.1.0`.

### If you published by mistake

Within 72 hours, npm allows unpublishing:

```powershell
npm unpublish @say-css/core@0.1.0 --force
```

After that window, or if other packages depend on it, deprecate instead:

```powershell
npm deprecate @say-css/core@0.1.0 "Broken build, use 0.1.1"
```

Deprecation keeps the version installable but warns users.

---

## 6. Optional: automated publishing with GitHub Actions

Manual publishing is fine to start. When you want releases from CI, use npm **trusted publishing** (OIDC) instead of a long-lived token.

1. On npmjs.com, open the package, then **Settings** → **Trusted publishing**.
2. Add a GitHub Actions publisher for `TechDinith/say-css` and the `release.yml` workflow.
3. Add this workflow:

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: https://registry.npmjs.org
      - run: npm ci
      - run: npm run build
      - run: npm publish --provenance --access public
```

For the very first publish, npm cannot yet configure trusted publishing for a package that does not exist, so publish `0.1.0` manually first, then add OIDC for later versions.

If you prefer a token instead, create a **Granular Access Token** with publish rights for `@say-css/core`, store it as the `NPM_TOKEN` repository secret, and set `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` in the publish step. Never commit a token.

---

## 7. Release checklist

```text
[ ] Own the @say-css scope (or renamed the package)
[ ] npm whoami works
[ ] git status is clean
[ ] node scripts/gen-utilities.mjs
[ ] node scripts/gen-types.mjs
[ ] node scripts/build.mjs
[ ] npm pack --dry-run looks right
[ ] Tarball installs and renders in a scratch project
[ ] Version bumped appropriately (first release: 0.1.0)
[ ] README install commands and CDN URLs use the correct name/version
[ ] npm publish
[ ] npm view @say-css/core version matches
[ ] CDN URL returns CSS
[ ] npm package page renders the README
[ ] git push --follow-tags
```

---

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `E402 Payment Required` | You do not own the `@say-css` scope, or a private scoped package needs a paid plan | Create/join the `say-css` org, or rename the package |
| `E403 Forbidden` | Not logged in, no publish rights, or 2FA not satisfied | `npm login`, check org membership, provide OTP |
| `ENEEDAUTH` | No auth token on this machine | `npm login` |
| `EOTP` | Account requires a one-time password | Re-run and enter the OTP, or use `--otp=123456` |
| `EPUBLISHCONFLICT` | That version already exists | Bump the version |
| `npm.ps1 cannot be loaded` | PowerShell execution policy | Use `npm.cmd`, or set `RemoteSigned` for the current user |
| `404` from jsDelivr right after publishing | CDN cache has not caught up | Wait a minute and retry, or purge on jsDelivr |

---

## What gets published

The `files` allowlist in `package.json` controls the tarball:

```text
dist/          say.css, say.min.css
src/           source CSS
scripts/       build, JIT, color and type generators
plugins/       Vite plugin
types/index.d.ts
README.md      (always included)
LICENSE        (always included)
package.json   (always included)
```

`preview.html`, `progress.md`, the VS Code extension, and `node_modules` are intentionally excluded. `types/classes.json` is also excluded because the VS Code extension ships its own copy and consumers only need the `.d.ts`.
