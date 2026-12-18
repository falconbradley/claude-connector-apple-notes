# Apple Notes MCP

A Claude Desktop extension that gives **Claude fast access to Apple Notes** on macOS. Reads come straight from Notes.app's local store — searching thousands of notes, *including full body text*, takes **milliseconds** and works even when Notes.app isn't running — while Notes.app remains the sync and auth engine (iCloud, On My Mac, anything Notes supports), so no credentials are ever handled. Writes — create, append, rewrite, new folders, move — go through Notes.app's native scripting interface.

Packaged as an [MCPB desktop extension](https://support.claude.com/en/articles/12922929-building-desktop-extensions-with-mcpb) with the Apple Notes icon and one-click install.

Sibling project: [claude-connector-apple-mail](https://github.com/falconbradley/claude-connector-apple-mail) — the same architecture for Apple Mail.

---

## What it does

| Tool | Description |
|------|-------------|
| `get_stats` | Total notes, pinned, trashed, password-protected, folder and account counts |
| `list_folders` | Every account/folder with note counts |
| `search_notes` | Rich search: free text over titles, snippets, **and full body text**; folder, date range, pinned, hashtag/mention. Every result includes clickable open-in-Notes links |
| `get_note` | Full note with body, checklist items and their checked states, and metadata |
| `get_note_link` | An `applenotes://` deep link + a clickable http link for the note |
| `open_note_in_notes` | Open a note directly in Notes.app (for chat UIs that block custom URL schemes) |
| `get_selected_notes` | The notes you currently have selected in Notes.app, with bodies and checklist items — for "this note" / "what I'm looking at" |
| `list_note_attachments` | Everything embedded in a note: images, PDFs, scans, drawings, tables, links — with on-disk paths |
| `get_attachment` | One attachment by id, including its file path on disk |
| `read_table` | A table embedded in a note, as structured rows and as Markdown |
| `list_tags` | Every hashtag and mention across all notes, with counts and the notes using them |
| `create_note` | Create a new note (optionally in a specific folder) — synced natively by Notes.app. Supports Markdown rich text |
| `append_to_note` | Append plain text to an existing note |
| `update_note` | Replace a note's body (overwrites — use `append_to_note` to add without replacing). Keeps the note's title unless you pass a new one. Refused on checklist notes |
| `create_folder` | Create a new folder in any account |
| `move_note` | Move a note into an existing folder |

## How it works

Notes.app remains the **sync and auth engine** — it holds your Apple ID / iCloud credentials natively and continuously mirrors every note to disk. This server has two engines on top of that:

### Fast read path (default, needs Full Disk Access)

Reads are served directly from Notes.app's local store:

- **`~/Library/Group Containers/group.com.apple.notes/NoteStore.sqlite`** — the Core Data store holding every note, folder, and account (titles, snippets, dates, pinned/locked state). Searches complete in **milliseconds**, and don't require Notes.app to be running.
- **Note bodies** are gzip-compressed protobufs inside the same store; the server decompresses and parses them with a minimal wire-format reader to extract the full plain text — which is what makes fast *body* search possible.

No credentials are ever handled: the server is a read-only consumer of data Notes.app has already synced. The store is opened read-only (`PRAGMA query_only`) and never mutated. The only extra requirement is **Full Disk Access**, granted once in System Settings — see [Permissions](#permissions) for the `uv` gotcha.

The Core Data schema varies across macOS releases (entity ids and column names drift: `ZTITLE1` vs `ZTITLE`, `ZACCOUNT4` vs `ZACCOUNT7`, …), so the server introspects the live schema at runtime and adapts. Run `uv run python -m apple_notes_mcp.selftest` from a terminal with Full Disk Access to verify the fast path on your machine.

**Password-protected notes are respected**: their bodies are encrypted in the store and are never decrypted — the server returns metadata only and says why.

### Clickable open-in-Notes links

Every search/note result carries two links:

- **`notes_link`** — an `applenotes://showNote?identifier=<uuid>` deep link. Works from Terminal (`open '<url>'`) and native apps — but most chat UIs (including Claude Desktop and Claude Code) block custom URL schemes in rendered links.
- **`open_link`** — `http://127.0.0.1:<port>/open/<id>?t=<token>`. Chat UIs open http links fine: the click routes through your browser to a tiny localhost-only server inside the extension, which tells macOS to front Notes.app on that note. Requests require a per-install random token (persisted, so links in old conversations keep working); the endpoint's only capability is focusing Notes — it never serves note content.

There is also an `open_note_in_notes` tool so Claude can jump to a note directly without any clicking.

### JXA fallback + writes

When Full Disk Access is missing, reads transparently fall back to a **JXA (JavaScript for Automation)** bridge scripting Notes.app (much slower, and Notes.app must be running). Search results include an `engine` field (`"sqlite"` or `"applescript"`) so you can tell which path served them. Set `APPLE_NOTES_MCP_DISABLE_FAST=1` to force the JXA path.

Writes — creating notes and folders, appending, rewriting a body, moving notes — always go through Notes.app scripting (Automation permission), so Notes.app owns every mutation and syncs it to iCloud itself. The note ids used by scripting (`x-coredata://…/ICNote/p<n>`) line up 1:1 with the fast path's ids, so the two engines compose cleanly.

Notes derives a note's **title from the first line of its body**, which makes `update_note` subtler than it looks: replacing the body would rename the note to whatever the new first line is. So when you don't pass a `title`, the server reads the note's current title and re-emits it as the first line — the note keeps its name — and skips that if your new body already starts with the title, so it never ends up duplicated. Pass `title` explicitly to rename.

### Rich text

Write tools take `format="markdown"` to produce real formatting rather than plain text:

```
create_note(title="Plan", body="**Ship** it by *Friday* — see [the doc](https://ex.com)",
            format="markdown")
```

Notes' scripting body is HTML, but Notes keeps only part of what it is handed. What follows was established empirically — by writing a probe note covering every candidate construct and decoding the note's internal format to see what actually survived:

| Markdown | Result in Notes |
|---|---|
| `**bold**`, `__bold__` | **bold** |
| `*italic*`, `_italic_` | *italic* |
| `~~strikethrough~~` | struck through |
| `` `code` `` | monospace (Courier) |
| `[text](url)` | a real link — the URL is stored, not just underlined text |
| `- item` | bulleted list |
| `1. item` | numbered list |
| `# Heading` | **bold text**, not a Notes heading style (see below) |

**What Notes silently drops.** Colour, font size, superscript, and blockquotes are ignored — the *text* always survives, only the styling is lost. Headings are the subtlest case: `<h1>`/`<h2>`/`<h3>` render bold but do not become Notes' own semantic Title/Heading paragraph styles, so a heading looks bold rather than becoming a heading proper.

**Checklists cannot be written at all** — see below. Markdown checkbox syntax (`- [ ]`) produces an ordinary bullet, so it is deliberately not advertised as supported.

`format` defaults to `"plain"`, which escapes everything and formats nothing. That keeps existing behaviour byte-for-byte identical and means a note containing `*asterisks*` or `# hashes` is never reformatted behind your back. An unrecognised `format` value is rejected rather than quietly treated as plain, which would otherwise publish raw Markdown markers into a note.

Markdown is converted in-process — no third-party dependency is added to the shipped bundle for it.

### Attachments

Attachments resolve entirely from the local store — no scripting, no Notes.app. Each note's attachments are rows in the same Core Data store, and the files themselves sit beside it:

```
Accounts/<account-uuid>/Media/<media-uuid>/<generation>/<filename>
```

The generation directory changes when an attachment is edited, so the server globs it rather than assuming it. `list_note_attachments` reports a friendly `kind` (image, pdf, link, table, scan, drawing, contact) alongside the raw UTI, and link attachments expose the target `url` directly.

Attachments backed by a real file report `file_path`, `size_bytes`, and `has_local_file: true` — read or open that path directly; the server never copies or modifies it. Tables, links, and drawings have **no file by design** (their content lives in the store, not on disk), so `has_local_file` is false for them — that is not a pending iCloud download.

### Tables

Notes does not keep a table in the note body. The body carries a single U+FFFC placeholder, and the table itself lives in the attachment row's `ZMERGEABLEDATA1` as a gzipped **CRDT document** — the structure Notes uses so two devices can edit the same table and merge the result.

That structure is decoded in-process (`tables.py`), so tables come back on the fast path with no scripting and no Notes.app:

- `read_table` returns a table as structured `rows` and as `markdown`
- `get_note` renders a note's tables **inline as Markdown**, and also returns them structured in `tables`

Two details are worth recording, because getting either wrong yields output that looks plausible and is wrong:

**Row and column order needs an indirection.** The ordered set that gives row order lists *ordering* UUIDs, not the identity UUIDs used as cell keys. The ordering's own contents dictionary maps one to the other. Miss it and every cell lookup misses — the table decodes as the right shape, entirely empty.

**Attachment order is document order, not row-id order.** Attachments must be matched to their placeholders through the identifiers in the note's attribute runs. Sorting by the attachment table's primary key looks right and is wrong: a note edited over time has tables whose row ids do not follow the order they appear in. This was caught by cross-checking decoded tables against Notes' own HTML rendering, where four of six tables in one note came back correctly decoded but attributed to the wrong position.

Verified against every table in a real store — all 24 decode, and each was compared cell-for-cell against Notes' own rendering.

Placeholders for everything else render as what they point at: `[image: beach.jpeg]`, `[link: https://…]`, and dividers, hashtags and mentions as their own text.

### Hashtags and mentions

`get_note` returns a note's `hashtags` and `mentions`; `list_tags` aggregates them across every note with counts and the notes using them; and `search_notes(tag=…)` filters by one. The leading `#`/`@` is optional and matching is case-insensitive, so `tag="brad"` finds `@Brad`.

Notes stores these as **inline attachments that carry no link back to their note**, so they are associated the same way table placeholders are — through the identifiers in each note's attribute runs.

Classification keys off the **display text**, not the token identifier. That matters: the three inline-attachment kinds observed use three unrelated identifier conventions — `HASHTAG` for a hashtag, `_1344dcf4db5a2ba12b98daf7ea1bede1` for a mention, `com.apple.notes.inlinetextattachment.dividerline` for a divider — and two different people were seen sharing a single mention identifier. The leading `#`/`@` is the only reliable signal.

The same mechanism also carries dividers (`---`) and inline calculation results, which render in the body text but are deliberately not treated as tags.

**A real hashtag or mention only exists if it was typed in Notes.app.** Text that merely looks like `#tag` is ordinary text: writing `#alpha` through the scripting interface produces no hashtag token at all (verified — zero `ICHashtag` rows and no attribute-run reference resulted). So this is a read-only feature, like checklists and tables, and `list_tags` will not show tags that were never tokenised.

### Read-only checklists

With Full Disk Access, `get_note` and `get_selected_notes` show completed items as `- [x]` and open items as `- [ ]` in `body_text`. Each note also includes `checklist_items` in document order. Here is a packing list example.

```json
[
  {"text": "Pack socks", "checked": true},
  {"text": "Bring passport", "checked": false}
]
```

Blank items are omitted. The `has_checklist` flag still detects an empty checklist. The AppleScript fallback cannot read checkbox state, so its empty item list cannot tell you whether the note contains a checklist.

AppleScript turns checkboxes into ordinary bullets when it rewrites a note. When the local store detects a checklist, `append_to_note` and `update_note` refuse to rewrite the note even with `force`. The scripting fallback cannot detect checklists or apply that protection. Use Notes.app to toggle or edit items.

The same tools also refuse notes carrying very large attachments, since Notes.app inlines attachments as base64 when a body is rewritten (one note here produced an 11 MB body). That refusal *is* overridable with `force=true`, because it is a performance risk rather than data loss.

### Reading the current selection

`get_selected_notes` is the one read with no fast-path equivalent: the local store records no UI selection, so it asks Notes.app. Selection specifiers expose little beyond an id, so the ids are handed straight back to the normal read path — meaning titles and bodies come back correctly, and the selection tool costs one cheap scripting call. It returns `count` (how many are selected) alongside the notes actually included, so a selection larger than `limit` is visible rather than silently truncated.

---

## Requirements

- macOS 13 Ventura or later
- Notes set up with at least one account
- Python 3.11+
- Claude Desktop (with extension support)

---

## Installation

### Option 1: Desktop Extension (recommended)

Download the latest `.mcpb` from [Releases](../../releases), then **double-click** to install.

Or build from source:

```bash
git clone https://github.com/falconbradley/claude-connector-apple-notes.git
cd claude-connector-apple-notes
./build.sh
```

Then double-click `dist/apple-notes-<version>.mcpb` (or drag it into Claude Desktop).

The extension appears in **Settings > Extensions** with the Apple Notes icon.

### Option 2: Manual MCP config

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "apple-notes": {
      "command": "uv",
      "args": ["run", "--project", "/path/to/claude-connector-apple-notes", "apple-notes-mcp"]
    }
  }
}
```

### Permissions

Two macOS permissions matter:

1. **Full Disk Access** (for the fast read path): System Settings > Privacy & Security > Full Disk Access > enable **uv**. Claude Desktop launches extension servers through a helper that makes the spawned process itself responsible for permissions, so macOS attributes FDA to the `uv` launcher binary — enabling Claude Desktop alone is *not* sufficient. If `uv` isn't in the list, add it with **+** (press ⌘⇧G to paste a path): the installed extension uses `~/Library/Application Support/Claude/uv-runtime/<version>/uv` — the fallback's error message prints the exact path — while a manual `claude_desktop_config.json` setup uses whichever `uv` is on your `PATH` (e.g. `~/.local/bin/uv`). Then quit Claude (⌘Q) and reopen it; macOS reads this permission only at launch. Without FDA, reads still work via the slow scripting fallback. (Enable your terminal app too if you want to run the selftest.)
2. **Automation** (for writes and the fallback): Notes.app must be running for writes; macOS prompts automatically on first use — click **OK**. If the prompt doesn't appear, check System Settings > Privacy & Security > Automation.

### Using several Apple connectors

This connector is one of a family of Claude Desktop extensions for Apple apps — [Mail](https://github.com/falconbradley/claude-connector-apple-mail), [Messages](https://github.com/falconbradley/claude-connector-apple-messages), [Contacts](https://github.com/falconbradley/claude-connector-apple-contacts), [Calendar](https://github.com/falconbradley/claude-connector-apple-calendar), [Reminders](https://github.com/falconbradley/claude-connector-apple-reminders), **Notes** — and they share the same setup quirks:

- **Install them one at a time.** Opening several `.mcpb` files at once can leave Claude Desktop showing only the last install dialog, so the others silently never install. Approve each dialog before opening the next, then check **Settings → Extensions**.
- **Permissions belong to `uv`, not Claude.** Claude Desktop launches every extension through the same bundled `uv` and macOS attributes their privacy grants to it. Full Disk Access granted once to `~/Library/Application Support/Claude/uv-runtime/<version>/uv` covers Mail, Notes, Messages, and Reminders together; the Contacts, Calendars, and Reminders panes list the connectors as **uv**. Permission errors print the exact path in use, ready to paste.
- **Re-grant after Claude Desktop updates `uv`.** The `<version>` folder changes and macOS treats the new binary as a new app. Symptoms: Mail and Notes searches report `"engine": "applescript"` and get slow, Messages reads and Reminders tags fail with a Full Disk Access error.
- **Restart after granting.** Quit Claude (⌘Q) and reopen it — macOS reads Full Disk Access only at launch.
- **Verify.** Ask Claude for each connector's stats (`get_stats`). For Mail and Notes, a search result's `engine` should be `"sqlite"`.

---

## Usage examples

Once installed, just ask Claude naturally:

- *"Find my note about the HVAC contractor"*
- *"Search my notes for anything mentioning crème fraîche"*
- *"What notes did I edit this week?"*
- *"Show me my pinned notes"*
- *"Read my 'Chase IRA Accounts' note"*
- *"Create a note in Recipes titled 'Weeknight pasta' with this ingredient list…"*
- *"Write up these meeting notes with bold headers and a bulleted action list"*
- *"Append today's meeting takeaways to my 'Meeting notes' note"*
- *"Summarize the note I have open"* / *"What am I looking at?"*
- *"Rewrite this note's body to clean up the formatting"*
- *"Make a folder called Travel and move my Japan notes into it"*
- *"What's attached to my Cannon Beach note?"* / *"Show me the PDF from that note"*
- *"What links have I saved in my notes?"*
- *"Pull the cost table out of my remodel note"*
- *"What have I tagged #remodel?"* / *"Which notes mention @Brad?"*
- *"Open that note in Notes"*

---

## Building from source

```bash
# Install mcpb CLI (one time)
npm install -g @anthropic-ai/mcpb

# Build the extension
./build.sh

# Or manually:
mcpb validate manifest.json
mcpb pack . dist/apple-notes-<version>.mcpb
```

### Project layout

```
claude-connector-apple-notes/
├── manifest.json              # MCPB desktop extension manifest
├── icon.png                   # Apple Notes icon (512x512)
├── icons/                     # Multi-size icons
├── pyproject.toml             # Python package + dependencies
├── build.sh                   # Test, check, and pack build script
├── src/
│   └── apple_notes_mcp/
│       ├── server.py          # MCP tools (FastMCP)
│       ├── notestore.py       # Fast SQLite read engine
│       ├── protobuf.py        # Note body wire-format reader
│       ├── applescript.py     # JXA bridge to Notes.app (writes + fallback)
│       ├── hybrid.py          # Engine selection
│       ├── weblink.py         # Localhost open-in-Notes redirector
│       ├── selftest.py        # Fast-path verification
│       ├── richtext.py        # Markdown -> the HTML subset Notes honours
│       ├── tables.py          # CRDT table decoder
│       └── models.py          # Pydantic data models
├── tests/                     # Unit tests (synthetic store fixture, mocked JXA)
└── .github/workflows/         # CI (tests + manifest checks) and release
```

### Tests

```bash
uv run pytest -q
```

No test touches Notes.app or needs Full Disk Access: the store tests build a synthetic `NoteStore.sqlite`, and the write/selection tests mock the JXA bridge. `tests/test_server.py` additionally launches the real server over stdio and completes an MCP handshake, which is what catches SDK drift — the store tests pass perfectly well against a server module that no longer imports.

---

## Roadmap

**Phase 1 — Read (v0.1)**
- [x] List folders and accounts with counts
- [x] Search notes (title, snippet, full body, folder, dates, pinned)
- [x] Read full note body as plain text
- [x] Clickable open-in-Notes links

**Phase 2 — Write (v0.2)**
- [x] Create notes (in any folder)
- [x] Append to existing notes
- [x] Replace/update note body
- [x] Create folders
- [x] Move notes between folders
- [x] Read the current Notes.app selection
- [ ] ~~Pin / unpin~~ — **not possible.** Notes.app's scripting dictionary exposes no `pinned` property (verified against `sdef /System/Applications/Notes.app`), so the only route would be writing `ZISPINNED` directly into `NoteStore.sqlite`. That would break the read-only-store invariant and race Core Data and CloudKit sync, so this server won't do it.

**Phase 3 — Rich content (v0.3 – v0.4)**
- [x] Rich text on write: bold, italic, strikethrough, monospace, links, bulleted and numbered lists (v0.4)
- [x] Attachments (list, retrieve, resolve to files on disk)
- [x] Link attachments expose their target URL
- [x] Read checklist text and checked states in `get_note` and `get_selected_notes`
- [ ] ~~Checklists (toggle)~~ — **not possible.** Notes' scripting interface cannot represent checkbox state in either direction (verified both ways), so the write tools refuse checklist notes instead
- [x] Tables (read as Markdown) — decoded from the gzipped CRDT payload in `ZMERGEABLEDATA1` (v0.5)
- [ ] Tables (write) — would mean synthesising a CRDT document; not attempted
- [x] Hashtags and mentions — extracted, listed store-wide, and searchable (v0.6)

---

## Security & privacy

- Read operations never modify your notes: the store is opened with `PRAGMA query_only` and URI `mode=ro` — the local store is never written to, by any code path.
- Write operations go through Notes.app scripting only, and **nothing is ever deleted** — there is no delete tool, and no tool removes a note or a folder. One tool does overwrite: `update_note` replaces a note's body, and the previous body is not recoverable from this server (Notes.app's own version history still applies). Every other write is additive: `create_note`, `create_folder`, `append_to_note`, and `move_note` (which relocates a note without altering its content).
- `update_note` refuses password-protected notes, and both write tools refuse notes containing checklists rather than destroy their state.
- Attachment reads are read-only and never copy or move your files: the server reports the path a file already occupies inside Notes' own container.
- Password-protected (locked) notes stay locked: their bodies are encrypted at rest and this server never attempts decryption — metadata only.
- No data leaves your machine — this is a local MCP server. Notes.app keeps sole custody of account credentials (iCloud sign-in etc.).
- The open-in-Notes link redirector binds to 127.0.0.1 only, requires a per-install random token on every request, and can only focus Notes.app on a note — it never serves note content.
- macOS-only (`"platforms": ["darwin"]` in manifest).

---

## Troubleshooting

**Reads are slow / `engine: "applescript"` in results**
Full Disk Access is missing for the `uv` binary. See [Permissions](#permissions), then disable/re-enable the extension.

**"Automation permission denied"**
Go to **System Settings > Privacy & Security > Automation** and ensure Claude Desktop (or Terminal) is allowed to control Notes.app. Then restart Claude Desktop.

**Writes fail with "Notes.app scripting failed"**
Notes.app must be running for writes. The server launches it automatically, but the very first write after login can race the launch — retry once.

**Extension doesn't appear after install**
Make sure you're running a recent version of Claude Desktop that supports MCPB extensions. Restart Claude Desktop after installing.

---

## Releasing

Every connector in the family releases the same way:

1. Bump the version in `pyproject.toml`, `manifest.json`, and `src/apple_notes_mcp/__init__.py`, then run `uv lock` so `uv.lock` matches. CI fails if the three disagree.
2. Add a section for the version to [CHANGELOG.md](CHANGELOG.md).
3. Commit, tag `vX.Y.Z`, and push the tag: `git push origin main vX.Y.Z`.

The [release workflow](.github/workflows/release.yml) then checks the tag matches all three version files, runs `./build.sh` (tests, manifest and tool checks, pack), and publishes `apple-notes-X.Y.Z.mcpb` to a GitHub release whose notes are that version's CHANGELOG section.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

---

## License

[MIT](LICENSE)
