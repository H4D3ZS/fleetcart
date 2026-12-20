# Security triage: Laravel 8.83.27 — 24 advisories, one critical

Prepared by automated triage with independent verification (GHE-AI-OPS-03 §5), 2026-12-20.
**No dependency is changed by this branch.**

## What is installed

| | |
| --- | --- |
| `composer.json` requires | `laravel/framework: ^8.0`, `php: >=7.3.0` |
| `composer.lock` resolves | **laravel/framework v8.83.27** |

v8.83.27 is the **final 8.x release**. The 8.x line is past end of life, so no further security
releases will be published for it. There is no patched 8.x for any advisory below.

## The critical one

**GHSA-f9x3-7vq9-cph6** — Laravel TokenGuard authentication bypass through non-string API credentials.
Severity **critical**, CVSS **9.2**. Vulnerable range `< 10.50.4`; first patched **10.50.4**.

v8.83.27 is inside that range. This is a public-internet, actively pushed e-commerce application, so
treat it as a live authentication-bypass exposure, not a theoretical one. Reachability is confirmed below: the `api` guard uses the `token` driver.

An earlier automated pass rated this group "high" and proposed a lockfile bump to 12.74.0. Independent
verification **contradicted** that: the lock is 8.83.27 (not 10.x/12.x as assumed), which puts it
inside the critical range the first pass had downplayed, and `composer.json`'s `^8.0` plus `php >=7.3`
means 12.74.0 is not reachable by `composer update` at all.

## Why one jump will not do it

The 24 advisories split by the release that fixes them:

| Fixed in | Advisories | Notable |
| --- | ---: | --- |
| **10.50.4** | 1 | **the critical TokenGuard bypass (CVSS 9.2)** |
| 12.53.0 – 12.67.0 | 4 | SQL injection in the PostgreSQL query grammar (GHSA-hmj2-jgmw-v4m4), `in`/`Rule::in` bypass, signed-URL mode confusion |
| 12.71.0 – 12.74.0 | 19 | JSON-body DoS, numeric-validation DoS, Blade XSS, mass-assignment guard bypass, TrustProxies IP spoofing, signed-URL expiry bypasses |

So **10.50.4 clears the critical**, and only **12.74.0** clears the whole set.

## Staged modernization path

Laravel does not support skipping majors; each step has its own upgrade guide. PHP must move first:
Laravel 10 requires PHP ^8.1, Laravel 11 requires ^8.2, Laravel 12 requires ^8.2. `composer.json`
currently allows PHP 7.3.

| Stage | Target | Clears | Main work |
| --- | --- | --- | --- |
| 0 | PHP 8.1+ on the runtime, raise `php` in `composer.json` | — | confirm extensions and hosting support 8.1; run the suite on 8.1 before touching the framework |
| 1 | Laravel **9.x** | — | symfony 6 upgrade, flysystem 3, `$casts` changes. Mechanical but wide |
| 2 | Laravel **10.50.4** | **the critical bypass** | PHP 8.1 floor, native types in stubs, dropped `dispatchNow`. **Stop here if time is short: the CVSS 9.2 is gone** |
| 3 | Laravel **11.x** | — | slimmed skeleton, new config layout, PHP 8.2 floor |
| 4 | Laravel **12.74.0** | the remaining 23 | mostly additive after 11 |

Stage 2 is the security-meaningful milestone. Stages 3 and 4 are hygiene and can follow on a normal
cadence.

## Interim mitigation while stages 0–2 are planned

The critical advisory is an authentication bypass triggered by **non-string API credentials** — a
request supplying, for example, an array or boolean where a token string is expected. Until the
framework is upgraded, reject such requests before they reach `TokenGuard`:

- Add middleware on the API routes that rejects the request when the bearer token, `api_token`
  input or `Authorization` header is present but not a string.
- Equivalently, enforce it at the edge in nginx or the WAF for the API path.

This is a mitigation, not a fix, and it must be verified against the advisory's reproduction before it
is relied on.

**Reachability is confirmed.** `config/auth.php` defines:

```php
        'api' => [
            'driver' => 'token',
        ],
```

The `token` driver *is* `TokenGuard`. The critical advisory is therefore reachable in this
application, not hypothetical, and the urgency is real.

## Also on this repository

`fleetcart` has **100 open alerts** in total. Beyond the framework: `tar` (10), `node-forge` (9),
`league/commonmark` (7), `postcss` (6), `phpoffice/phpspreadsheet` (4). Those are separate work items;
`mtdowling/jmespath.php` is locked at **2.6.1** and independent verification noted its default
`AstRuntime` is unaffected unless `JP_PHP_COMPILE` is enabled, so it is lower priority than first rated.

## Verification status

Verified: all 24 advisory IDs, severities, CVSS scores, ranges and patched versions (GitHub Advisory
Database); the locked framework version and PHP constraint (`composer.lock`, `composer.json`); Laravel's
published PHP requirements per major.

Also verified: the `api` guard uses the `token` driver in `config/auth.php`, so `TokenGuard` is
reachable here.

**Not verified:** nothing was built, installed or executed against this repository — no PHP toolchain
or database was provisioned. The interim mitigation is reasoned from the advisory text, not from a
reproduction, and no exploit was attempted.

**Do not merge as a fix.** This branch changes no dependency.
