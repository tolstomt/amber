# Amber MT handoff

Continue in the Windows workspace at `C:\Users\tolst\Documents\CODE\AMBER`. Custom release source lives in the separate Git checkout `amber-pdf-capture` under that directory. Run Git commands for custom releases with `git -C amber-pdf-capture`. Read the outer workspace's `AGENTS.md`, `CLAUDE.md`, and `.agents/rules/local-release-policy.md` before working there. Keep the nested checkout, standalone binaries, and private database backups out of upstream commits.

## Releases and branches

| Local tag | Source commit | Changes included |
|---|---|---|
| `v0.25.0.01MT` | `fa2750a9` | PDF area capture as a source-linked image extract and a Keep as PDF option for URL imports |
| `v0.25.0.02MT` | `c9391f8c` | Also preserves Wikipedia Parsoid equations during import |
| `v0.25.0.03MT` | `51a72ce0` | Also collects multiple PDF passages and figures into one extract, with a Source regions menu |
| `v0.25.0.04MT` | `4571fb26` | Also keeps previously collected regions visibly highlighted while drafting |

The latest standalone is `standalone\v0.25.0.04MT\Amber.exe` in the outer workspace. Keep `WebView2Loader.dll` beside it. The Windows executable reports `0.25.0` internally. Use the `MT` release label for the folder and tag. The next custom release on this upstream baseline is `v0.25.0.05MT`.

The active stable development branch is `local/v0.25.0.03MT`. Use the release tag to identify shipped source. The upstream PR branch `feat/pdf-capture-wikipedia` at `482a3713` was prepared from upstream history and contains Priority 1, the Wikipedia fix, and the PDF roadmap. Priority 2 and its draft highlights are on the stable development branch. The combined branches and MT tags are local. The original Wikipedia-only fix `c0ebc00f` is on `fork/fix/wikipedia-parsoid-math` in the outer checkout. In both checkouts, `origin` is `ambercrew/amber` and `fork` is `tolstomt/amber`. Fetch upstream and carry missing changes onto an `origin/main`-based branch for PR work.

## Test status and desktop walkthrough

The user verified Priority 1 visually using [Attention Is All You Need](https://arxiv.org/pdf/1706.03762), Figure 1 on PDF page 3. Priority 2 passed 336 relevant tests before the highlight change. With the highlight change, TypeScript, lint, and 106 PDF-viewer tests passed. The optimized `v0.25.0.04MT` build completed and both packaged files matched the build output by hash.

The November 29, 2026 desktop walkthrough exercised the existing `v0.25.0.04MT` standalone; no new executable was built. Its migration tree exactly matched the outer checkout's `v0.25.0` tag (`61c733c68b44df17b743b1c3728f3d702210a859`), and its executable SHA-256 matched the nested release output (`3F075E50701A2669A59FA8409D8749965A2B398BAD85C0AE8CF578C5E12EBEAB`). The test imported the URL with **Keep as PDF**, collected the opening abstract passage and title on page 1, and captured Figure 1 with its caption on page 3. Blue draft overlays survived adding another selection, zooming from 100% to 75%, and returning to page 1. **Finish** created one extract with the three pieces in collection order; reopening it exposed an editable rich-text field and the saved figure. The content's **Origin → Derived from** link exposed **Source regions (3)** with separate page-1 entries and a page-3 figure entry. The second page-1 entry was selectable, and the figure entry jumped to page 3. A fresh passage draft was then canceled: its blue overlay and draft actions disappeared, and the parent still had exactly one child extract.

The test document remains in the collection as `1706.03762` (learning asset `cf85cf25-52b6-494b-ad50-f5e5b27fb87a`), with the child `The dominant sequence transduction models are`. Amber was left open on that child in editing mode. This walkthrough did not exercise rotated pages, offline reopening, occlusion, save-failure recovery, performance, or old → new → old compatibility. Those broader roadmap gates remain open.

Import the PDF URL using **Keep as PDF**. Add a text selection and a captured figure using **Add to extract**, then select a passage on another page. Check that earlier pieces stay blue when changing zoom or returning to their page. Choose **Finish** and verify one editable extract contains the pieces in collection order. Follow **Origin → Derived from** and use **Source regions** to jump to each region, including two regions on one page. Repeat with **Cancel draft** and verify that the blue overlays disappear. Plain text selections use the renderer's text output. Area capture preserves visual formatting.

Use **Origin below the extract's content** for region-aware navigation. The editable Origin field in the right sidebar has a general parent-navigation arrow, which opens the parent without the Source regions context. Source navigation can hide the PDF toolbar; scrolling up to the document start reveals it again.

Priority 3 in the outer workspace's `docs/pdf-processing-roadmap.md` is independently scheduled chapters or page ranges (the roadmap is not currently present in this stable checkout). The next development step is to establish a stable-readable section representation on disposable databases before enabling section writes. Priorities 4 and 5 cover selected-area OCR and remaining reader interactions.

## Unreleased: Add to extract for rich text

The stable checkout now extends **Add to extract** to the shared selection menu for text learning assets (including imported articles), extracts, and card front/back editors. Collection is scoped to one open element and shared across its article splits or card sides. Each addition saves immediately into one ordinary child extract; **Finish collecting** ends the collection and **Open extract** opens the saved result. Leaving the source ends collection without discarding saved material. This differs from the PDF's transient draft: there is no Cancel draft for these already-saved additions. The existing one-click Extract and Cloze actions remain separate.

`useExtractCollection.ts` preserves ordered rich-text fragments, reads the target afresh before appending, and links successful additions using the existing `HighlightNode` representation and one extract id. Source highlights are omitted with an inline message if the source changed or unmounted during the save; the selected content is still saved. Failed saves do not add a highlight or increment the count, and concurrent clicks are ignored. No migration or dependency was added. The feature has not been packaged into `v0.25.0.05MT` or verified in a native desktop build. Before packaging, run the backup gate again: Amber was left open during source work.

Validation: the broader viewer/PDF regression run passed 295 tests; after adding the empty-target and menu-action cases, the focused collection/highlight/menu run passed 38 tests. TypeScript, full ESLint, and the frontend production build passed.

## Stable build and database

The installed upstream baseline is `v0.25.0` with schema `0019`. The MT builds above use the same migrations. Compare the next build's migrations against the installed stable tag. Before building or launching a local release, close Amber and verify the database backup under `%APPDATA%\dev.amberapp.amber\backups\`. Include `amber.db-wal` and `amber.db-shm` when present. The workspace has encountered write restrictions at that location. Use an isolated restored copy for database compatibility tests.

For `v0.25.0.04MT`, the user approved the backup `2026-11-28-1929-backup`. The live database had since changed, so a verified current copy was also made at `amber-pdf-capture\.git\local-backups\20261128-194153-212-04MT`. Recheck backup freshness for the next build.

Before the November 29 walkthrough, Amber was verified closed and the live database and any sidecars were copied with hash verification to `%APPDATA%\dev.amberapp.amber\backups\20261129-082544-513-04MT-walkthrough\`. An earlier backup from the same session is `20261129-082420-112-04MT-walkthrough`; keep both. The desktop helper's explicit-path launch unexpectedly opened the installed Amber first; it was closed without importing anything, the backup was refreshed, and the standalone was launched from its existing Explorer folder. Its returned process path confirmed `standalone\v0.25.0.04MT\Amber.exe`. Sandbox process enumeration could not see desktop Amber processes; use an approved unsandboxed process check for future backup gates.

Build the frontend in the nested checkout with TypeScript and Vite. The existing Node packages are in the outer workspace's `node_modules`. Build with the Windows GNU Rust toolchain using MinGW and `PROTOC` from `C:\rtools45\x86_64-w64-mingw32.static.posix\bin`. The successful standalone command was `node ../node_modules/@tauri-apps/cli/tauri.js build --no-bundle --config .git/standalone-override.json`. The override disables the frontend pre-build command and updater artifacts. Copy `Amber.exe` and `WebView2Loader.dll` from `src-tauri\target\release` into a fresh numeric standalone folder, verify hashes, then tag the source commit.
