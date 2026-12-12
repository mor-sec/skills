# skills

Skills for [Claude Code](https://claude.com/claude-code) and other agents that load `SKILL.md` folders.

| Skill | What it does |
|---|---|
| [crypto-review](crypto-review/) | Scans a GitHub or GitLab repo for cryptography, produces a CycloneDX CBOM, assesses post-quantum (PQC) risk, and proposes a pragmatic migration plan: hybrid key exchange, TLS 1.3, PQC signatures and certificates. |
| [websphere-liberty-upgrade](websphere-liberty-upgrade/) | Moves a Java 8 app off WebSphere traditional onto Liberty with IBM Semeru 25, in phases you choose: scans for WebSphere-only APIs and Java 25 blockers, writes the Liberty `server.xml`, makes the code changes and reports what is verified. Also answers which Liberty fix pack to target. |
| [primefaces-upgrade](primefaces-upgrade/) | Upgrades a legacy PrimeFaces/JSF app in phases you choose (e.g. PrimeFaces 5 → 13 on Java 8 and javax, then Java 17 + CDI, then Jakarta), reports which CVEs affect the original and which the upgrade mitigates, and proves the UI is unchanged with Playwright tests and screenshot baselines captured from the original app. |

## Install

Requirements: `git` and Python 3. The scripts use the standard library only.

**For all your projects** (personal skill):

```bash
git clone https://github.com/mor-sec/skills.git
mkdir -p ~/.claude/skills
cp -r skills/crypto-review ~/.claude/skills/
```

**For one project** (shared with the team through the repo):

```bash
mkdir -p .claude/skills
cp -r /path/to/skills/crypto-review .claude/skills/
```

**Without git** (packaged release): download `crypto-review.skill` from the [latest release](https://github.com/mor-sec/skills/releases/latest). It is a zip archive:

```bash
mkdir -p ~/.claude/skills && unzip crypto-review.skill -d ~/.claude/skills/
```

Check the install:

```bash
python3 ~/.claude/skills/crypto-review/scripts/scan.py --selfcheck
```

Start a new Claude Code session so the skill is picked up.

## Update

```bash
cd skills && git pull && cp -r crypto-review ~/.claude/skills/
```

## Use

Open Claude Code in the repo you want reviewed (or give it a GitHub/GitLab URL) and ask in plain words:

- "Is our crypto quantum safe? Give me a CBOM and a migration plan."
- "Do a PQC readiness review of https://github.com/org/repo for CNSA 2.0."
- "Add a CI gate that blocks new quantum-vulnerable crypto in pull requests."

Or invoke it directly with `/crypto-review`.

Outputs go to `./crypto-review-out/<repo>-<date>/` in the current directory: a CycloneDX 1.6 CBOM, SARIF findings, a Markdown and HTML report, proposed diffs and issue drafts. Nothing is posted, applied or pushed unless you ask. Key material is redacted in every output.

The scanner is pattern-based: it finds crypto that is visible in source, config and committed files. Treat the report as a starting inventory to review, not as proof that nothing was missed.

### websphere-liberty-upgrade

Install it the same way (replace `crypto-review` with `websphere-liberty-upgrade`), check it with `python3 ~/.claude/skills/websphere-liberty-upgrade/scripts/inventory.py --self-test`, then ask:

- "What blocks moving this app from WebSphere ND 9.0.5 to Liberty on Semeru 25? Don't change code yet."
- "Do the Liberty move for orders-web: stay on javax, run on Semeru 21."
- "Which Liberty release should we standardize on? Is there an LTS?"

It works one phase at a time (Liberty on javax, then Semeru 21/25, then Jakarta EE) and writes `upgrade-reports/` in the project. Version facts are dated 2026-12-12; check `references/versions.md` against IBM's pages before relying on them.

### primefaces-upgrade

Install it the same way (replace `crypto-review` with `primefaces-upgrade`), check it with `python3 ~/.claude/skills/primefaces-upgrade/scripts/inventory.py --self-test` and `python3 ~/.claude/skills/primefaces-upgrade/scripts/cve_check.py --self-test`, then ask:

- "Which PrimeFaces CVEs apply to this app, and what are my upgrade options?"
- "Upgrade us to PrimeFaces 13 but stay on Java 8 and javax. The UI must not change."
- "Before we touch anything, give me a browser safety net for this PrimeFaces UI."

It records screenshot baselines from the original app first (Playwright, Node), works one phase at a time and writes `upgrade-reports/` in the project. CVE ranges in `references/cve-catalog.json` were checked on 2026-12-12; confirm against NVD/GHSA before relying on them.

## License

[MIT](LICENSE)
