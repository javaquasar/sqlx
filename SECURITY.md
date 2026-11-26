# Security policy

## Maintained version

`hydra-sqlx 0.8.6-hydra.1` is the planned HydraCache fork version. Security support applies to the current maintenance line.

## Private reporting

Use [GitHub private vulnerability reporting](https://github.com/javaquasar/sqlx/security/advisories/new). Include the affected fork and version. We aim to acknowledge the report within seven calendar days.

After confirmation, maintainers coordinate a fixed release, publish a GHSA, request a CVE where applicable, submit a RustSec advisory and yank affected releases as appropriate. Follow the [HydraCache advisory procedure](https://github.com/javaquasar/hydracache/blob/main/docs/SECURITY_ADVISORIES.md).

## Upstream tracking and retirement

This is a temporary fork. The [weekly upstream advisory check](https://github.com/javaquasar/hydracache/blob/main/.github/workflows/fork-upstream-advisories.yml) tracks its upstream package. Return to upstream SQLx when it supports the selected compiler and shares the fixed SQLite binding with Diesel. See the [fork decisions](https://github.com/javaquasar/hydracache/blob/main/docs/security/fork-decisions.md).

