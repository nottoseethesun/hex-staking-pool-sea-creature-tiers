# Security

This tool is **read-only**: it holds no private keys, custodies no funds, and
signs no transactions. The wallet and fund-safety attack surface of a trading bot
does not exist here — there is nothing to steal and no transaction to forge.

## Automated audit (three layers)

Run inside `npm run check`, which CI (`ci.yml`) runs on every push and pull
request. The standalone workflows, `security-audit.yml` (one job per layer) and
the daily `security-audit-production.yml`, are paused while the project is
inactive and run only when started by hand. The three layers:

- **Dependency CVEs** — `npm run audit:deps` (`scripts/audit-deps.js`): runs
  `npm audit --json` and fails on every high or critical advisory except the
  entries in its `ALLOWED` list, and on any `package.json` override that no
  longer keeps one out. It fails closed when `npm audit` cannot produce a
  report. It then runs `npm run audit:zizmor`, which checks every archive of
  zizmor's release, and the program in it, against the SHA-256
  crypto-price-fetchers pins
  ([The check pipeline](../engineering.md#the-check-pipeline)).
- **Security lint** — `npm run audit:security` (eslint-plugin-security +
  eslint-plugin-no-secrets + the custom `hexleague` rules).
- **Secret scan** — `npm run audit:secrets` (secretlint, recommend preset).

## Conventions

- `--max-warnings 0`: a security-lint finding must be fixed or suppressed with a
  documented per-line `-- Safe: <reason>` directive; never exclude a whole file.
- Two eslint-plugin-security rules are disabled with rationale:
  `detect-non-literal-fs-filename` (every path is a `__dirname`/constant such as
  `data/<chain>/...`) and `detect-object-injection` (bracket access uses
  program-owned keys — chain names, league ids — never untrusted input).
- Even though no keys are handled, `no-secret-logging` is kept as defence in
  depth so a future change can never start logging a secret.
- The lint checks the GitHub Actions workflows with zizmor, failing on a finding
  of high severity only
  ([The check pipeline](../engineering.md#the-check-pipeline)).
- Triage: high/critical CVEs are fixed immediately (update, replace, or document
  and monitor if there is no fix); lower severities are assessed for reachability.
- "Document and monitor" means an `ALLOWED` entry in `scripts/audit-deps.js`:
  the advisory's GHSA id plus the reason it is tolerated. An entry goes there
  only when no patched release exists. The gate fails once an entry no longer
  matches a high or critical finding, so it comes off when the fix lands.
- A `package.json` override that keeps a vulnerable version out of the tree
  needs an `OVERRIDES` entry in `scripts/audit-deps.js` saying why. The gate
  re-resolves the lockfile without each override (in a temp copy, no install)
  and audits the result; it fails when dropping an override brings back no high
  or critical advisory, so the override comes off once upstream moves on. An
  override with no entry, or an entry with no override, fails the gate too.
