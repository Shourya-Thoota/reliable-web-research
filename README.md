# Reliable Web Research

An agent skill for live web research with strict numbered citations. It answers factual questions from fresh, reliable primary sources, never Wikipedia or wikis, with one-to-one numbered inline citations, an explicit As-of date, and honest uncertainty.

**By [Vibhav Thoota](https://github.com/Shourya-Thoota) / [Pansophy LLC](https://github.com/Shourya-Thoota).**

## What it does

- **Mandatory live search.** At least one live web search per substantive request, including quick questions and follow-ups. No answering factual questions solely from training memory.
- **Strict numbered inline citations.** Every citation is a bare numbered Markdown link like `[1](URL)`, placed immediately after the claim it supports. No publisher-name parentheticals, no descriptive anchors.
- **One-to-one Sources section.** Every researched answer ends with a numbered `## Sources` list matching the inline numbers exactly, one URL per entry, with title, issuer, dates, and access date.
- **Primary sources only.** Official agencies, filings, court records, peer-reviewed journals, and established newsrooms. Wikipedia and crowdsourced wikis are discovery aids at most, never final citations.
- **Canonical deduplication.** Mirrors and regional copies of the same release share one number. No padded source lists.
- **As-of dates.** Current or evolving topics always carry an explicit As-of date, with event, publication, and access dates kept distinct.
- **Evidence-weighted disagreement.** Conflicting sources are compared on dates, definitions, methods, and independence, then weighted by evidence quality, not equal airtime.
- **Honest limitations.** Access gaps, stale evidence, single-source dependence, and failed verifications are disclosed plainly. No invented sources, URLs, quotes, or verification claims.

## What it is not

Not an official Perplexity skill, not a disclosure of proprietary instructions, and not a guarantee of accuracy. It is an original research procedure that respects the host application's governing policies, and passing its structural audit check never establishes that claims are true.

## What's inside

```
SKILL.md                            # Research contract and workflow
references/source-policy.md         # Claim-specific source and evidence policy
references/research-basis.md        # Public design foundations and verification standards
assets/answer-template.md           # Flexible output guide for researched answers
assets/audit-template.json          # Audit trail for deep research deliverables
scripts/validate_audit.py.txt       # Structural check for completed audits (plain text)
scripts/test_validate_audit.py.txt # Tests for the audit validator (plain text)
```

## Install

This is an [Agent Skill](https://agentskills.io) (a `SKILL.md` package). Clone it into your agent's skills directory:

```bash
git clone https://github.com/Shourya-Thoota/reliable-web-research ~/.claude/skills/reliable-web-research
```

Works with any agent that supports the Agent Skills format (Claude Code, Perplexity Computer, and others). Copy the `.py.txt` scripts to `.py` files, or paste them into a Python runtime, before running them.

## License

[MIT](LICENSE), Copyright (c) 2026 Pansophy LLC.
