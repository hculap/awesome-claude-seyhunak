# Contributing to Awesome Claude

Thanks for helping keep this list accurate. The Claude platform moves fast — a stale model ID or an outdated beta header is actively harmful, so **corrections are as valuable as additions**.

## What belongs here

- **Production-relevant** resources a team would actually deploy or study from.
- **Canonical sources** — Anthropic documentation over a blog summary of Anthropic documentation.
- **Current facts** — if a model ID, price, header, or exam figure has changed, fix it.

## What does not belong here

- Marketing pages, affiliate links, or SEO content farms.
- Abandoned projects (no commits, releases, or doc updates in a long while).
- **Exam braindumps.** See below — this is a hard rule.

## Exam integrity policy

This repository does **not** accept:

- Real or recalled exam questions from any Anthropic or Pearson VUE exam.
- Content that would violate the Pearson VUE candidate agreement or any NDA.
- Claims that a resource provides "actual exam questions."

Question *patterns* — synthesized scenarios that teach the underlying concept — are welcome. Verbatim items are not. PRs containing them will be closed without merge.

## Fact provenance

Certification content must distinguish sources:

| Marker | Meaning |
|---|---|
| 📄 | Official Anthropic or Pearson VUE source, linked |
| *(unmarked)* | Community-reported — must say so in surrounding prose |

Third-party preparation providers have already published conflicting figures (notably exam pricing). If a number is not on an official page, say where it came from and note that the Partner Academy exam guide is authoritative.

## Formatting

- Entries go in tables, not bullet lists, matching the surrounding section.
- Tool names are bold and linked: `[**Name**](url)`.
- Descriptions are one sentence, non-marketing, and say *when* you'd reach for it.
- Symbols: ⭐ recommended default · 🔓 open source · 💰 paid · ☁️ managed · 🆓 free · 🧪 beta · 📄 official.
- End every major section with `**[⬆ back to top](#-table-of-contents)**` followed by `---`.
- Add new sections to the two-column table of contents.

## How to contribute

```bash
# 1. Fork and clone
git clone https://github.com/<your-username>/awesome-claude.git
cd awesome-claude

# 2. Create a branch
git checkout -b add-awesome-resource

# 3. Edit README.md, then commit
git commit -am "Add <Resource> to <Section>"

# 4. Push and open a pull request
git push origin add-awesome-resource
```

In the PR description, state which section you changed and — for any factual claim — where the fact came from.

## Reporting problems

[Open an issue](https://github.com/seyhunak/awesome-claude/issues/new) for dead links, retired model IDs, changed pricing, superseded beta headers, or revised exam blueprints. Include the source you checked.
