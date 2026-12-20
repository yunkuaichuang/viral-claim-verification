---
name: viral-claim-verification
description: Viral Claim Verification
---

# Viral Claim Verification

Verify a viral tech / open-source claim (especially "god-level", "X万 stars", "free") against primary sources before trusting or sharing it.

## Input

A viral post/claim: screenshot, link, or pasted text. Must include who said it, when, and the exact wording.

## Output

- Verdict: REAL / OVERHYPED / FAKE (one line).
- Claim-by-claim scorecard: each claim rated TRUE / HALF-TRUE / EXAGGERATED / ONLY SELF-REPORTED / FALSE, with the evidence for each.
- Suitable / unsuitable scenarios.
- Unverified items: explicitly listed, not filled with guesses.
- Sources: every factual claim cited to a primary source (repo page, README, issue, article).

## Workflow

### 1. Capture the claim
- Exact wording, author, date, platform. If the original post can't be located, say so (don't verify a paraphrase as if it were the original).

### 2. Find the primary source
- Repo (owner/name/URL), official docs, README. If no primary source exists, stop — mark UNVERIFIABLE.

### 3. Verify identity
- Owner, license, creation date, repo URL. Confirm the repo is the one the post means (watch for same-name traps: PyPI same-name package, lookalike repos).

### 4. Verify the headline number (stars)
- Live star count, fork count, watcher count, commit count, open issues.
- Growth curve: dated snapshots (smooth growth vs sudden spike). A sudden spike with no matching event is a yellow flag.
- Watcher ratio (watchers / stars). Well under 1% is a yellow flag — stars = popularity, not quality proof.
- No stargazer audit exists → say so; don't claim "no bot stars" as verified.

### 5. Verify each claim against README / code
- Go claim by claim. For each, check the README, docs, and (where it matters) the code.
- Ratings:
  - TRUE: confirmed by primary source or code.
  - HALF-TRUE: true in a narrower sense than claimed (e.g. "failover" only on some channels, "free" only within free-tier limits).
  - EXAGGERATED: the real scope is materially smaller than claimed.
  - ONLY SELF-REPORTED: rests on README wording alone, code not audited.
  - FALSE: contradicted by primary source.
- Don't trust marketing language. "Automatic", "all", "zero", "never" are the words that usually hide the exaggeration.

### 6. Check independent evidence
- Hacker News, Reddit, blogs, benchmarks, real user reports. No independent coverage = weaker evidence.
- Prefer controlled tests / live runs over testimonials.

### 7. Check security
- Independent audit? CVE? Malicious-behavior report? SECURITY.md?
- Supply chain: install-from-main (unpinned), PyPI same-name, sponsors (especially scraping/CAPTCHA vendors), token disclaimers.
- Code not audited → don't claim security properties (0600, never-uploaded, no exfiltration) as verified. Upstream backends may still send URLs/queries to third parties; cookies = full sessions.

### 8. Check risks
- ToS violations (scraping logged-in channels), account ban risk, rate limits, breakage when platforms change, legal exposure.
- If the README itself warns of ban risk, quote it — the project's own warning is strong evidence.

### 9. Deliver the verdict
- One-line verdict + scorecard + suitable/unsuitable + unverified items + sources.
- Suitable: usually supervised personal research, not production data platform, not ToS-safe on logged-in channels.

## Rules
- Never trust the viral post's numbers; verify against primary sources.
- Stars = popularity, not quality. A high star count never proves a claim.
- Distinguish marketing language from verified facts.
- Mark unverified items explicitly. Never fill a gap with a guess.
- Cite every factual claim to a source. Note the date of each source where it matters.
- If the viral post itself can't be located, say so plainly.
