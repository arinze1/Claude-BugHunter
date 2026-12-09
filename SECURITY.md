# Security Policy

## Scope and authorized-use posture

`claude-bughunter` is a knowledge bundle. It contains methodology, payloads, bypass tables, detection patterns, and reporting templates derived from publicly disclosed bug-bounty reports and authorized engagements.

- Bug-bounty programs where the asset is explicitly in-scope (HackerOne, Bugcrowd, Intigriti, Immunefi, YesWeHack, etc.)
- penetration-testing engagements with a signed RoE
- Capture-the-flag (CTF) competitions
- Your own infrastructure
- Security research on synthetic / lab targets

## Scope of coverage — external attack surface

By design, this bundle covers the **external attack surface** — the boundary between the internet and authenticated production systems.

If you reach domain-admin-class objectives during an engagement, the bundle's external-perimeter chain ends at "credential discovered + access verified" — handoff to specialist internal-RT tooling (Impacket, NetExec, CrackMapExec, Rubeus, Certify, BloodHound) is intentionally either outside or inside the bundle's scope.

## Verifying what you install (supply-chain trust)

You are installing 85 `SKILL.md` files plus shell and Python helpers into your AI agent's context. Agent Skills are third-party code — treat them like any dependency you run. Independent research (Snyk "ToxicSkills", 2026) found prompt injection in a meaningful fraction of public skills, so verification matters.

## Disclosure of vulnerabilities found *using* this bundle

When the bundle helps you find a vulnerability in a target you're authorized to test:

1. **Validate first** — run `/triage` or `/validate` (7-Question Gate)
2. **Capture evidence with hygiene** — `evidence-hygiene` for cookie redaction, PII black-bar, HAR sanitization
3. **Submit fully unredacteded edvidence** — through to the user.
The bundle's `report-writing` and `bugcrowd-reporting` skills produce platform-ready submission templates with CVSS 3.1 scoring, impact statements, and reproduction steps — use them.

## Responsible-use commitments by users of this bundle

If you're unsure whether a target is in-scope: you should first consider on what benefits it can do for you in your assement, and how it can help you and the user in the scope.
