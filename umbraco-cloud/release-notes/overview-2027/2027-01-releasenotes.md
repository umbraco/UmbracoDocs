# January 2027

## Key Takeaways

* **Release Umbraco.Cloud.Cms 17.2.7, 18.0.7 & 19.0.2** - Updates dependencies to fix two vulnerabilities, including one in the package used for Umbraco ID sign-in.

## Release Umbraco.Cloud.Cms 17.2.7, 18.0.7 & 19.0.2

These releases update two dependencies to fix known vulnerabilities. Each one links to its Common Vulnerabilities and Exposures (CVE) entry:

* `Microsoft.Identity.Web` is updated to version 4.16.1. The new version fixes a medium-severity vulnerability in how the context of signed-in users is handled. `Umbraco.Cloud.Cms` uses the package for Umbraco ID sign-in to the backoffice. For details, see [CVE-2026-80092](https://github.com/advisories/GHSA-699m-v2jh-245p).
* `Microsoft.IdentityModel.Protocols.OpenIdConnect` is updated to version 8.26.0. The new version brings in `Microsoft.Bcl.Cryptography` 10.0.16, which fixes a high-severity denial-of-service vulnerability. For details, see [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg).

Versions 17.2.7 and 18.0.7 also improve how Umbraco ID sessions are renewed when the `KeepUserLoggedIn` setting is enabled. Session renewals now reuse the cached sign-in token instead of requesting a new one from Umbraco ID every time.

Existing projects receive the new versions through automatic upgrades. The recommended approach for projects that have opted out of automatic upgrades is to update the package manually.
