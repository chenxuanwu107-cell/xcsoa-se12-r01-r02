# XCSOA SE12 — R01 & R02

**Stops coding agents from silently dropping hard constraints (`"must not upload"`), turning negotiable tech guesses (`"Redis might help"`) into mandatory requirements, and hiding shared-device contention inside fake dependency cycles or unexecuted "verified" handoffs.**

`v0.1.0-rc.2` (Pre-release) · `METHOD_RESEARCH_CANDIDATE` · `MODEL_BEHAVIOR_NOT_RUN` · `CUSTOM_LICENSE / SOURCE_AVAILABLE / LEGAL_REVIEW_REQUIRED`  
[中文](README.zh-CN.md) · [Quick Start](docs/QUICK_START.md) · [Examples](docs/COMBINED_EXAMPLE.md) · [Known Limitations](docs/RESEARCH_STATUS.md#known-limitations) · [License](LICENSE) · [Security](SECURITY.md)

## 30-Second Mount (Zero Dependencies · No Xuanwu AI Required)

Copy either standalone folder (or both) into your host's skills directory (keep `SKILL.md`, `references/`, `examples.md`, `tests/`, and root `LICENSE` notices intact):

```bash
git clone https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02.git
mkdir -p .agents/skills && cp -R xcsoa-se12-r01-r02/skills/r01-requirements xcsoa-se12-r01-r02/skills/r02-coordination .agents/skills/
# Codex / Gemini / Cursor / Claude Code: use .agents/skills/, .cursor/skills/, or .claude/skills/ as required by your host
```

## Decision Contrast: Without Skill vs. With R01 + R02

> Prompt: *"Keep this offline tool on SQLite; do not upload customer data. Redis might help. Two independent test suites share one exclusive test device; planning only."*

| Dimension | Without Skill (Common Failure) | With R01 + R02 (Grounded in [R01 SKILL.md](skills/r01-requirements/SKILL.md) & [R02 SKILL.md](skills/r02-coordination/SKILL.md)) |
| --- | --- | --- |
| **Negations & Tech Guesses** | Recommends managed cloud DB or telemetry; treats `Redis` as a hard requirement. | **Preserves negations & separates constraints from proposals (R01 §1–§2)**: keeps `offline`, `SQLite`, and `no upload` binding; marks `Redis` negotiable; scopes unknowns only to dependent decisions. |
| **Logical DAG vs. Resources** | Runs two suites in parallel or draws a false dependency loop over the shared device. | **Separates logical edges from resource waits (R02 S2)**: keeps two independent tasks + one exclusive device queue under its existing admission owner; does not invent capacity or permission to run. |
| **Acceptance & Handoff** | Uses fast latency as proof of user independence; marks draft plan `"ready / verified"`. | **Refutable acceptance & purpose-bound handoff (R01 §4, R02 S3)**: separates proxy latency from outcome; marks execution `NOT_RUN` and labels the handoff `FOR_REVIEW` only when review is intended. |

## Skills in This Package

| Skill | Use it for | Entry |
|---|---|---|
| **R01 Requirements Engineering** | Faithful constraints & negations, bounded clarification, refutable acceptance intent | [SKILL.md](skills/r01-requirements/SKILL.md) · [Guide](skills/r01-requirements/README.md) · [Examples](skills/r01-requirements/examples.md) |
| **R02 Engineering Coordination & Handoff** | Consumable plans, dependency vs. resource separation, purpose-specific handoffs, bounded replanning | [SKILL.md](skills/r02-coordination/SKILL.md) · [Guide](skills/r02-coordination/README.md) · [Examples](skills/r02-coordination/examples.md) |

Use either Skill alone, or combine them (R01 produces a bounded requirements note; R02 consumes it). A clear ordinary task stays short; there is no mandatory twelve-role chain, scheduler, runtime, authority service, or model.

<details>
<summary>Quick prompt template & release status (v0.1.0-rc.2, research boundaries, native compatibility)</summary>

### Minimal Prompt Example

```text
Use r01-requirements. This personal offline tool must use SQLite and must not
upload customer data. Prepare acceptance intent for a local draft only.
Preserve those hard constraints; identify only decision-relevant unknowns.
```

See [R01 examples](skills/r01-requirements/examples.md), [R02 examples](skills/r02-coordination/examples.md), and [combined example](docs/COMBINED_EXAMPLE.md) (all synthetic expected walkthroughs, not observed model runs).

### Release, Research & Verification Status

- **Current pre-release**: [v0.1.0-rc.2](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases/tag/v0.1.0-rc.2) (supersedes the initial [v0.1.0-rc.1](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases/tag/v0.1.0-rc.1) preview; see [Releases](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases)).
- **R01 W8**: `HUMAN_FREEZE_PENDING`. Original five-responsibility method retained; W4 patches not adopted.
- **R02 FR1**: `FROZEN_RESEARCH_CANDIDATE / NOT_ACTIVE`, five-step core retained.
- **Behavioral evaluation**: `MODEL_BEHAVIOR_NOT_RUN` on the 24 exposed JSON test designs; historical limited local smoke is reported separately in [Tests](docs/TESTS.md) and [final publication review](reports/FINAL_PUBLICATION_REVIEW.md). No benchmark score, pass rate, adoption count, or production qualification is claimed.
- **Codex native compatibility is UNVERIFIED**: native initialization was blocked; discovery and explicit invocation are `NOT_RUN` (see [Native Acceptance](NATIVE_ACCEPTANCE_REPORT.md) and [Quick Start](docs/QUICK_START.md)).
- **SE12 portfolio**: [R03 Architecture Designer](https://github.com/chenxuanwu107-cell/xcsoa-se12-r03) is published separately (`v0.1.0-rc.1`); R04–R12 remain nine future positions in [Roadmap](ROADMAP.md). Ordinary use of R01/R02 never requires all twelve roles.

</details>

## License Summary

Adopted **XCSOA Individual & Independent Professional Use License v0.1.0** (adopted 2026-11-03 by **yidewen** / `chenxuanwu107-cell`, effective prospectively from authorized public publication of `v0.1.0-rc.2`; `v0.1.0-rc.1` retains its historical pre-adoption notice):

- **Permitted**: individual commercial projects and independent freelancers serving paid enterprise clients (who may use and commercialize ordinary deliverables that do not embed protected Skill content or grant runtime access).
- **Not permitted without separate authorization**: employee use for an employer, organizational operational deployment, corporate APIs, managed integration, and proxy operation.
- **Source-Available, not OSI Open Source**: applicable GitHub platform terms and mandatory legal exceptions remain. Independent title clearance and lawyer review remain pending (`LEGAL_REVIEW_REQUIRED`).

<details>
<summary>Legal documents, provenance ledger, and 50-file audit index</summary>

- **License & legal**: [LICENSE](LICENSE) · [English pointer](legal/LICENSE-CANDIDATE.en.md) · [Chinese reference translation](legal/LICENSE-CANDIDATE.zh-CN.md) · [FAQ](legal/FAQ.md) · [Legal review](legal/REVIEW.md) · [Platform disclosure](legal/PLATFORM_PATHS.md)
- **Provenance & maintenance**: [Source ledger](provenance/SOURCE_LEDGER.json) · [Adaptation map](provenance/ADAPTATION.md) · [Rights audit](legal/RIGHTS_AUDIT.md) · [50-file scope](FILE_LIST.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)
- **Checks & security**: `python3 -B tools/check_release.py` and `python3 -B -m unittest discover -s tests -v` ([Tests](docs/TESTS.md)). GitHub Private Vulnerability Reporting is enabled for confidential security reports ([SECURITY.md](SECURITY.md)); ordinary feedback belongs in [Issues](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/issues).

</details>
