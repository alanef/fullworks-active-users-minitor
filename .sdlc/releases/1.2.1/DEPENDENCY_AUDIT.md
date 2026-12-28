# Dependency Audit: 1.2.1

**Date:** 2026-12-28T15:20:51Z
**Commit:** e8efe19

| Tree | Policy | Exit | Result |
|---|---|---|---|
| plugin composer (no dev) | block | 0 | none shipped |
| root composer (tooling) | warn | 0 | clean |
| npm (dev env / build) | warn | 1 | advisories |

## plugin composer (no dev)
```
fullworks-active-users-monitor/composer.json absent: the plugin ships no Composer dependencies.
```
## root composer
```
No security vulnerability advisories found.
```
## npm
```
### repository root (exit 1)
node-semver has Regular Expression Denial of Service (ReDoS) in range parsing - https://github.com/advisories/GHSA-rfgr-cjwv-66j6
fix available via `npm audit fix`
node_modules/semver

simple-git  <=4.0.0
Severity: critical
simple-git Affected by Command Execution via Option-Parsing Bypass - https://github.com/advisories/GHSA-jcxm-m3jx-f287
simple-git has blockUnsafeOperationsPlugin bypass via case-insensitive protocol.allow config key enables RCE - https://github.com/advisories/GHSA-r275-fr43-pm7q
simple-git is vulnerable to Remote Code Execution - https://github.com/advisories/GHSA-hffm-xvc3-vprc
simple-git unsafe-operation guard does not block trailer command configuration - https://github.com/advisories/GHSA-x6jw-m9v5-85vh
simple-git allows command execution through unblocked Git configuration includes - https://github.com/advisories/GHSA-g4wm-2vf7-vfgr
simple-git: unsafe-operations plugin bypass via git long-option abbreviation (--receive-p/--exe) -> command execution (residual of CVE-2026-28291) - https://github.com/advisories/GHSA-858h-whjf-mvg5
fix available via `npm audit fix`
node_modules/simple-git

ws  8.0.0 - 8.22.2
Severity: high
ws: Memory exhaustion DoS via unbounded automatic pong responses - https://github.com/advisories/GHSA-37g9-w4hg-h9qr
fix available via `npm audit fix`
node_modules/ws
  @php-wasm/node  0.1.18 - 3.1.68
  Depends on vulnerable versions of ws
  node_modules/@php-wasm/node
  @php-wasm/xdebug-bridge  2.0.2 - 3.1.68
  Depends on vulnerable versions of ws
  node_modules/@php-wasm/xdebug-bridge

yaml  2.0.0 - 2.8.2
Severity: moderate
yaml is vulnerable to Stack Overflow via deeply nested YAML collections - https://github.com/advisories/GHSA-48c2-rrv3-qjmp
fix available via `npm audit fix`
node_modules/yaml

25 vulnerabilities (11 moderate, 11 high, 3 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

```
