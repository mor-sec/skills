# skills

Skills for [Claude Code](https://claude.com/claude-code) and other agents that load `SKILL.md` folders.

| Skill | What it does |
|---|---|
| [crypto-review](crypto-review/) | Scans a GitHub or GitLab repo for cryptography, produces a CycloneDX CBOM, assesses post-quantum (PQC) risk, and proposes a pragmatic migration plan: hybrid key exchange, TLS 1.3, PQC signatures and certificates. |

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

## License

[MIT](LICENSE)
