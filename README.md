# Flawless Extraction (working title)

**Status:** first full draft complete (29 chapters, ~69k words), awaiting editor review.

High fantasy with a transplanted cyberpunk setting, a kung fu movie vibe (fights over lost manuals), and a
history of cyclically collapsing magical civilizations.

## Roles
- **Author/drafter:** Claude
- **Editor / story consultant:** AceMueller. Has final say on story, characters and tone.

## Layout
| Path | Purpose |
|---|---|
| `source/` | The editor's original material (cyberpunk setting etc.). Reference only; not edited by Claude. |
| `bible/` | Canon: world, history, characters, style rules, timeline |
| `outline.md` | Chapter-by-chapter beats |
| `chapters/` | Draft prose, one file per chapter |
| `notes/editorial-log.md` | Every editorial decision, newest first. Claude reads this before any work. |

## Workflow
1. Claude drafts on a branch and opens a PR (one chapter or bible change per PR).
2. The editor comments on the diff.
3. Claude revises, and the editor merges.
4. Decisions that outlive the PR get recorded in `notes/editorial-log.md`.
