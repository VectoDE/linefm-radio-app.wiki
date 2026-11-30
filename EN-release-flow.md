> Automatisch aus [`docs/en/release-flow.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/release-flow.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Release flow

From a change to the download. Checking the files: [Verify release files](Doku-RELEASE-VERIFIZIEREN) (German). Store flows in detail: [Store pipelines](Doku-stores-pipelines) (German).

```mermaid
flowchart LR
    V0[Proposed change] --> CI[Required checks: format, analysis, tests, scanners]
    CI --> M[Merge to main]
    M --> R[release.yml: build, sign, attest]
    R --> GR[GitHub release with checksums, SBOM, signatures]
    GR --> V[verify-release.yml]
    GR --> G[Google Play]
    GR --> MS[Microsoft Store]
    GR --> SN[Snap Store]
    GR --> FH[Flathub preparation]
    GR --> WEB[Web hosting]
    GR -.-> AP[Apple, postponed]
```

- Every merge to `main` produces a signed pre-release: `0.1.0`, then `0.1.1`, `0.1.2` and so on; a closed milestone `0.N` raises it to `0.N.0`, and once only operator tasks are open it becomes `1.0.0-rc.N`, but only from `0.9.x` on (before that it stays in 0.x and the run summary says why); `1.0.0` only follows a release candidate.
- Without the Android upload key the release fails; an unsigned APK is never published.
- Pre-releases go to no store and not to the web. That starts with `1.0.0`, after the operator's approval.
- Each store pipeline runs only when its secrets are set and skips cleanly otherwise ([Secrets](Doku-secrets), German).
- Every release file has a checksum, a GitHub attestation and a cosign signature.
- Every change proposal title follows Conventional Commits (`type(scope): description`); `feat` and `fix` also need a `## Versionshinweis` section with one German sentence for users. The `pr-meta.yml` workflow checks both. The release notes start with these notes, grouped into new, improved, fixed and security; without a note, the description from the title is used.
