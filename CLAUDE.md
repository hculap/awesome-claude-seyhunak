# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A single-page curated list: `README.md` is the product. There is no build step, no package manager, and no test suite. Everything else in the repo exists to support that one file.

```
README.md                        # the entire deliverable
CONTRIBUTING.md                  # entry criteria + exam-integrity policy
CODE_OF_CONDUCT.md               # Contributor Covenant 2.1
LICENSE                          # MIT
.github/workflows/link-check.yml # lychee, on push/PR/weekly cron
```

## Commands

There is no local toolchain. The only automated check is link validation, which runs in CI. To reproduce it locally:

```bash
# Requires lychee (brew install lychee)
lychee --no-progress --max-retries 3 --timeout 20 \
  --accept 200,206,301,302,303,307,308,999 \
  --exclude 'star-history\.com' --exclude 'img\.shields\.io' \
  --exclude 'github\.com/.+/(stargazers|watchers)$' \
  './**/*.md'

# Check a single file
lychee README.md
```

Trigger CI manually via the `workflow_dispatch` event on the Link Check workflow.

## Structural conventions

`README.md` follows a strict shape. Breaking it silently breaks navigation, because every section is reachable only through the table of contents.

- **Two-column TOC.** A markdown table with "Build with Claude" on the left and "Learn & Get Certified" on the right. Adding a section without adding a TOC row orphans it.
- **Emoji-prefixed `##` headings.** Anchors derive from the heading: `## 🧠 Models & Specifications` → `#-models--specifications` (emoji drops to nothing, `&` drops, double space becomes double hyphen). Avoid variation-selector emoji (e.g. 🛡️) in headings — they leave a stray character in the anchor.
- **Every major section ends** with `**[⬆ back to top](#-table-of-contents)**` then `---`.
- **Tables over bullet lists.** Descriptions are one sentence and say *when* you'd reach for something, not what it is.
- **Symbol legend** is defined once in the About section: ⭐ recommended default · 🔓 open source · 💰 paid · ☁️ managed · 🆓 free · 🧪 beta · 📄 official source.

## Content rules that are easy to violate

These are the ones that matter most when editing:

**Two Anthropic tracks are deliberately kept separate.** Anthropic Academy (free, open to anyone, issues *course completion certificates*) is not the Claude Certification Program (paid, proctored via Pearson VUE, gated behind the Claude Partner Network, issues *certifications*). Conflating them is the error the certification sections exist to prevent — don't reintroduce it while editing.

**Fact provenance is load-bearing.** Anything sourced from an official Anthropic or Pearson VUE page carries 📄 and a link. Everything else — notably exam domain weightings and some pricing — is community-reported and must be labeled as such in surrounding prose, with a pointer to the Partner Academy exam guide as authoritative. Third-party preparation providers have already published conflicting figures.

**No exam braindumps.** `CONTRIBUTING.md` states this as a hard rule. The "Question Patterns & Traps" section contains *synthesized* scenarios teaching underlying concepts. Never add recalled or verbatim exam items.

**Technical facts go stale fast.** Model IDs, pricing, beta headers, and platform feature availability change between Claude releases. When updating, cross-check against the linked canonical source rather than editing from memory. Specific traps present in the current text:

- Model IDs are complete as written — never append a date suffix to an alias.
- Prompt-cache minimums are **not monotonic** across model generations (512 / 1024 / 2048 / 4096).
- Thinking defaults differ per model: on by default for Opus 5 / Fable 5 / Sonnet 5, off for Opus 4.8 / 4.7.
- Claude Platform on AWS (Anthropic-operated, bare model IDs) is a different product from Amazon Bedrock (AWS-operated, `anthropic.`-prefixed IDs).

**The blueprint mapping is a cross-reference.** "Exam Blueprints & Domains" contains a table mapping each exam domain to the technical section that covers it. Renaming or removing a technical section breaks those links — update the mapping in the same commit.

## Editing workflow

Repository state: this is not yet a git repository. Initialize before the first commit if that is intended.

Branch per change, one logical change per PR, and state fact provenance in the PR body — the same standard `CONTRIBUTING.md` asks of outside contributors.
