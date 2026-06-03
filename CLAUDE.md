# mcp-sep-2200-research

Two paired surveys of `content` vs `structuredContent` in MCP tool results — one for **clients** (how they convert a `CallToolResult` before forwarding it to the model) and one for **servers** (what they actually emit on the wire). Published as:

- **`client-survey.html`** — the styled web version of the **client** survey. All CSS lives in the sibling **`styles.css`** (linked, not inline).
- **`client-survey.md`** — the same client-survey content in Markdown (renders on GitHub).
- **`server-survey.html`** — the styled web version of the **server** survey. Reuses the same `styles.css`.
- **`server-survey.md`** — the same server-survey content in Markdown.
- **`index.html`** — a tiny meta-refresh redirect to `client-survey.html`, so the site root (`/`) still lands on the client survey. No content of its own; nothing to keep in sync.
- **`README.md`** — the repo landing page. Brief background plus pointers to the two surveys.

The two surveys are companions: the client survey explains what reaches the model, the server survey explains what servers put on the wire (verified against cloned servers in `../related-repos/servers/`). They cross-link to each other.

## IMPORTANT: keep `client-survey.html` and `client-survey.md` in sync

`client-survey.html` and `client-survey.md` are two renderings of the **same content**. Any change to the substance of one MUST be mirrored in the other **in the same commit**. They should never diverge in content.

Content that must match across both files:
- The four camps (A content-only, B structuredContent-first, C forward-both, D fallback) and their descriptions.
- The KPI/summary counts (e.g. 10 / 4 / 4 / 1).
- Every row of the survey table: client name, the pinned-commit link on the client name, "what reaches the model" text (including the *subtle* detail), camp letter(s), and the "Related links / PRs".
- The §1 "handled four ways" demo: the one generic server response and each camp's behavior, plus the "shape that survives every camp" recommendation.
- The "Split-path clients" notes and "The finding" section.
- The "Last updated" line — bump the date in **both** files on any meaningful content change.

Presentation-only changes (CSS in `styles.css`, HTML layout/classes, table styling) do **not** need to be reflected in `client-survey.md`. Only content does.

When you change content, update both files and verify the survey rows line up one-to-one (19 client rows; crewAI and VS Code each carry a second sub-repo link).

## IMPORTANT: keep `server-survey.html` and `server-survey.md` in sync

`server-survey.html` and `server-survey.md` are two renderings of the **same content** — the server-side survey. The same rule applies: any substantive change to one MUST be mirrored in the other **in the same commit**. They reuse `styles.css`; presentation-only changes don't need mirroring, only content does.

Content that must match across both files:
- The four camps (A content-only JSON text, B content-only rendered text, C dual-write, D schema-declared-then-dropped) and their descriptions.
- The KPI/summary counts (currently **8 / 10 / 3 / 1**) and the "18 of 22 content-only" / "3 dual-write" figures in the finding.
- Every row of the survey table: server name, the pinned-commit link on the server name, the "what's on the wire" text (including the *subtle* quirk note), camp letter(s), and the SDK/framework column. **22 server rows**, ordered camp A → B → C → D; exa carries split B/A badges.
- The §1 "same data, four wire shapes" demo (the four code samples and the "shape that travels best" recommendation).
- The "Cross-cutting notes" list and "The finding" section.
- The "Last updated" line — bump the date in **both** files on any meaningful content change.

The two surveys cross-link (`server-survey.md` ↔ `client-survey.md`); keep those links intact. Server rows are pinned to the SHAs of the clones in `../related-repos/servers/` — if a claim is re-verified against a newer SHA, update the link.

### Also check `README.md`

`README.md` is a separate landing page — concise background plus pointers to the two surveys. It deliberately does **not** repeat the survey's argument; it links to `client-survey.md` / `server-survey.md` instead. So don't mirror survey content into it. The one shared fact is the pointer to the surveys (`client-survey.md` / `client-survey.html`, `server-survey.md` / `server-survey.html`) — if those move, update `README.md` in the same commit.

## Editing the Markdown → syncing the HTML

The common workflow is to edit the prose in a `.md` file (it renders on GitHub and is easier to hand-edit), then mirror the change into its paired `.html`. The pairs are:

- `client-survey.md` ↔ `client-survey.html` (client survey)
- `server-survey.md` ↔ `server-survey.html` (server survey)

When mirroring `.md` text into `.html`, translate Markdown to the equivalent HTML and preserve the existing classes/layout — don't restyle:
- `**bold**` → `<strong>`
- `*italic*` → `<em>`
- `` `code` `` → `<code>`
- `[text](url)` → `<a href="url">text</a>`
- a Markdown table row → the matching `<tr>`/`<td>` cells already in the page

Only **content** crosses the `.md` ↔ `.html` boundary (see the two "keep in sync" sections above for exactly which content). Presentation — CSS in `styles.css`, HTML layout/classes — is HTML-only and has no Markdown counterpart. Bump the "Last updated" line in both members of the pair on any meaningful content change, and if the edit touches the survey pointer in `README.md`, update that in the same commit.

## Publishing

Single commit + push is enough. The footer links to `/commits/main` rather than a pinned hash, so it never needs a follow-up commit.
