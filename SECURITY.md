# Security policy

## Report a vulnerability

Do not report a security vulnerability in a public issue. Write to support@zonewarden.fr with the ZoneWarden version,
your operating system and the steps to reproduce. You can write in English or French.

- You get an answer within 5 working days, then news at each step until the fix.
- The fix is released as soon as possible, free of charge, and announced in the release notes with the severity and what to
  do. Please do not publish the details before that; we agree on a date with you.
- You are credited if you wish.

## Supported versions

Security fixes are made on the latest version, for the direct and the Steam editions: update to receive them.
ZoneWarden 1.x receives security fixes until **December 2031** at least.

## Check a download

Each installer comes with its software bill of materials (SBOM, CycloneDX format), `<installer>.cdx.json`, which lists the
components it contains. Both are signed together by this repository. To check them with the
[GitHub CLI](https://cli.github.com):

```bash
gh attestation verify <installer> --repo pfh59/ZoneWarden --predicate-type https://cyclonedx.org/bom
```

Without the GitHub CLI, compare the SHA-256 of the installer with the `SHA256SUMS` file of the release. Version 1.0.0 was
published before these files existed.
