# Security and data

## Base conception
- **Secrets and Git history:** A secret (password, API key, token, or connection string with credentials) grants access on its own and must never be stored in the repository. Because Git preserves full commit history, deleting a file in a later commit does not remove the secret from earlier commits or existing clones.
- **Two-step history verification:** Automated scanners such as **Gitleaks** detect secrets matching known patterns, while manual inspection (`git log --all -p`) catches patterns tools can miss (such as `user:password@host` inside URLs).
- **Incident response & secret rotation:** Any secret ever committed to history is considered compromised. Simply deleting the file or rewriting history is not enough; the secret must be **rotated** immediately, its exposure scope investigated, and the incident documented.
- **Passwordless authentication (OIDC):** Instead of static credentials, the CI/CD pipeline authenticates to Azure via OpenID Connect (OIDC). GitHub Secrets only hold non-secret identifiers (`AZURE_CLIENT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID`) to mask them from workflow logs, while Azure trusts only runs originating from this repository and the `main` branch.
- **Principle of least privilege:** Every identity should hold only the minimum permissions required at the narrowest possible scope (container registry rather than resource group; resource group rather than subscription), with no ability for pipeline identities to assign roles.
- **Defense in depth & data protection:** Additional layers include pinning external GitHub Actions to immutable commit hashes (supply chain security), scanning container images for known vulnerabilities (**CVE**) with **Trivy**, running the container as a non-root user (`node`), keeping secrets and PII out of Log Analytics workspaces, and verifying database backups against defined **RPO** and **RTO** targets.

## Before and after

### Before
- No automated or manual audit had been run across the full Git commit history to verify that credentials were never committed in earlier revisions.
- Role assignments and scopes for the pipeline and application managed identities had been configured in earlier modules without a formal least-privilege verification audit.

### After
- **Git history audited (clean):**
  - Scanned all 36 commits (`~119.41 KB`) with `gitleaks v8.30.1` — result: `no leaks found`.
  - Manually inspected all commit diffs with `git log --all -p` — confirmed that the only `Password=` matches are harmless `<password>` template placeholders introduced in commit `076d28d` (`WAYPOINT.md` and a code comment).
- **GitHub secrets verified:** Confirmed via `gh secret list` that only the three OIDC identifiers (`AZURE_CLIENT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID`) are stored, with no static passwords or keys.
- **Least-privilege RBAC verified (`az role assignment list`):**
  - `id-waypoint-pipeline-roman` holds `Contributor` scoped strictly to `rg-waypoint-roman` and `AcrPush` scoped strictly to `crwaypointroman`.
  - `id-waypoint-roman` holds `AcrPull` scoped strictly to `crwaypointroman`.
  - Neither identity has subscription-wide permissions or role-assignment privileges.
