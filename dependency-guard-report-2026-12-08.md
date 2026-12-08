```
═══════════════════════════════════════════════════════
  DEPENDENCY GUARD — Security Screening Report
  Package: cross-spawn@7.1.2 (from 7.0.6)  |  Ecosystem: npm
  Scope: readonly_bridge/package-lock.json, the_forge/package-lock.json
  Date: 2026-12-08
═══════════════════════════════════════════════════════

  Layer 1 — Lockfile Diff Audit        [GREEN]
    3 lines changed per lockfile (version/resolved/integrity). No new packages,
    package.json untouched. Identical to Dependabot PRs #26 and #27.

  Layer 2 — Dependency Tree             [GREEN]
    Single copy, pulled in only by @modelcontextprotocol/sdk (prod). Its
    dependencies are unchanged (which ^2.0.1, path-key ^3.1.0, shebang-command ^2.0.0).

  Layer 3 — Advisory Cross-Reference    [GREEN]
    GHSA-ghv9-86vm-4v8m / CVE-2026-137199 is listed on GitHub Advisory DB, GitLab
    Advisory DB, and in the upstream repo's security advisories. npm audit also
    lists GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f (affected range 7.0.0 - 7.1.0).
    All are Windows-only. 7.1.2 has no open advisories.

  Layer 4 — Package Provenance          [GREEN]
    Published by satazor, the sole historical maintainer (same as 7.0.6). The
    7.1.0 -> 7.1.2 releases came out on 2026-11-28/29, matching the advisory
    timeline. No install hooks ("prepare: husky" only runs for git installs,
    not registry tarballs). Source diff 7.0.6 -> 7.1.2 contains only the escaping
    and batch-file fixes in lib/, with no network, eval, or obfuscated code.

  Layer 5 — Cryptographic Integrity     [GREEN]
    sha512 of the downloaded tarball matches both the registry dist.integrity and
    the lockfile. It resolves to registry.npmjs.org. There is no npm provenance
    attestation, the same as historical releases.

  Layer 6 — Active Threat Intel         [GREEN]
    No reports of a cross-spawn compromise. The recent npm waves (Shai-Hulud
    variants, the Dec 2026 OIDC-token wave) do not list cross-spawn.

═══════════════════════════════════════════════════════
  VERDICT: SAFE TO INSTALL
═══════════════════════════════════════════════════════
```

Post-update: `npm audit` reports 0 vulnerabilities in all three packages, and `npm test` passed (160 passed, 2 skipped, 0 failed).
