# Dependency and packaging review

Reviewed 2026-11-29 for source 1.0.82. The review initially built unpacked only. A subsequent user-requested local 1.0.82 installer passed the gates; see the [packaging record](package-privacy.md#local-1082-installer). Nothing was published.

## Scope and privacy

Only repository source, dependency metadata, synthetic fixtures and packaged application files were inspected. No real vault, account, note, backup, browser profile or clipboard was accessed. The installed application was not launched.

## Dependency updates

The initial npm audit reported 12 affected dependency entries: six high and six moderate. Compatible updates were applied with `npm audit fix --ignore-scripts`, without `--force`. The lockfile now resolves electron-builder 26.18.1, xmldom 0.8.15, tar 7.5.24, js-yaml 4.3.2, fast-uri 3.1.9, undici 7.30.2/6.29.1 and patched brace-expansion versions, along with compatible transitive dependencies. Electron remains 45.3.2; direct production dependencies are unchanged.

After updating:

- Production-only npm audit: zero reported vulnerabilities.
- Full audit: zero high/critical and six moderate dependency entries, all from the minimatch dependency chain.

The remaining [minimatch advisory](https://github.com/advisories/GHSA-g3hv-75wg-m249) concerns CPU/memory amplification from attacker-controlled glob patterns with optimizationLevel >= 2. The patched release is 11.0.1, outside the affected build dependencies' declared ranges. npm proposes downgrading electron-builder to 25.1.0 with `--force`; that was not applied.

The inspected app-builder-lib file matcher uses repository-controlled patterns with `{ dot: true }`. No optimizationLevel override was found in app-builder-lib, builder-util or @electron/universal compiled JavaScript. These packages are development/build dependencies, not production dependencies. This limits the observed exposure but does not erase the audit finding. Follow up when upstream accepts a patched minimatch version, or separately validate a narrowly scoped override before adopting it.

## Verification

The first updated-tool build was rejected by the privacy gate because electron-builder now renames Electron 45's `electron_wer.dll` to `Secure Login Vault_wer.dll`. The rename was verified in app-builder-lib's `ElectronFramework.js`. The allowlist now permits the exact branded filename instead of the old filename; no wildcard was added.

- Syntax checks passed.
- Synthetic package privacy tests passed, including private/unknown file rejection, archive paths, dependency inventory, junctions and build hooks.
- Chromium and Firefox mocked navigation/fill tests passed with the updated test dependencies.
- Unpacked Windows build and its privacy/inventory gates passed.
- Electron fuse verification passed. RunAsNode remains intentionally enabled for the native helper; Node environment options and CLI inspect arguments are disabled, embedded ASAR integrity and ASAR-only loading are enabled.

The packaging configuration includes approved source/assets, native helper and browser resources. The Firefox XPI remains hash-pinned. These checks are not an independent security audit or proof that all dependencies are vulnerability-free. Installer signing remains a separate open item.
