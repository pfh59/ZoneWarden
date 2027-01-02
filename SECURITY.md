# Security Policy

ZoneWarden is proprietary software published by Pierre-François Huillet.

## Reporting a vulnerability

Please report a vulnerability by emailing **[support@zonewarden.fr](mailto:support@zonewarden.fr)**, with:

- the ZoneWarden version and edition (Steam or direct download);
- your operating system;
- the steps to reproduce.

Do not report it in a public issue. Please avoid disclosing it publicly until we have had a reasonable amount of time to
investigate and release a fix.

## What to expect

- We aim to acknowledge your report within **5 business days**.
- We aim to confirm whether we consider it a vulnerability within **10 business days**.
- We will keep you informed of progress and coordinate the disclosure date with you.
- The fix is announced in the release notes once it is available. We credit you unless you ask us not to.

ZoneWarden does not operate a bug bounty programme.

## Versions receiving security fixes

Security fixes are delivered in a new release of the current major version, free of charge for licence holders. To get a
fix, update to the latest release.

ZoneWarden 1.x receives security fixes until **December 2031** at least. See
[Supported versions](https://www.zonewarden.fr/docs/help/versions) for the status of each release.

## Checking a download

Each installer comes with its software bill of materials (SBOM, CycloneDX format), `<installer>.cdx.json`, which lists the
components it contains. This repository signs both together. To check them with the [GitHub CLI](https://cli.github.com):

```bash
gh attestation verify <installer> --repo pfh59/ZoneWarden --predicate-type https://cyclonedx.org/bom
```

Without the GitHub CLI, compare the SHA-256 of the installer with the `SHA256SUMS` file of the release. Version 1.0.0 was
published before these files existed.

## Scope

This policy covers the ZoneWarden application, in all its editions, and its licence server.
