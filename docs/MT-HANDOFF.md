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

## Test status and next walkthrough

The user verified Priority 1 visually using [Attention Is All You Need](https://arxiv.org/pdf/1706.03762), Figure 1 on PDF page 3. Priority 2 passed 336 relevant tests before the highlight change. With the highlight change, TypeScript, lint, and 106 PDF-viewer tests passed. The optimized `v0.25.0.04MT` build completed and both packaged files matched the build output by hash. The latest executable still needs a desktop walkthrough.

Import the PDF URL using **Keep as PDF**. Add a text selection and a captured figure using **Add to extract**, then select a passage on another page. Check that earlier pieces stay blue when changing zoom or returning to their page. Choose **Finish** and verify one editable extract contains the pieces in collection order. Follow **Origin → Derived from** and use **Source regions** to jump to each region, including two regions on one page. Repeat with **Cancel draft** and verify that the blue overlays disappear. Plain text selections use the renderer's text output. Area capture preserves visual formatting.

Priority 3 in `docs/pdf-processing-roadmap.md` is independently scheduled chapters or page ranges. Priorities 4 and 5 cover selected-area OCR and remaining reader interactions.

## Stable build and database

The installed upstream baseline is `v0.25.0` with schema `0019`. The MT builds above use the same migrations. Compare the next build's migrations against the installed stable tag. Before building or launching a local release, close Amber and verify the database backup under `%APPDATA%\dev.amberapp.amber\backups\`. Include `amber.db-wal` and `amber.db-shm` when present. The workspace has encountered write restrictions at that location. Use an isolated restored copy for database compatibility tests.

For `v0.25.0.04MT`, the user approved the backup `2026-11-28-1929-backup`. The live database had since changed, so a verified current copy was also made at `amber-pdf-capture\.git\local-backups\20261128-194153-212-04MT`. Recheck backup freshness for the next build.

Build the frontend in the nested checkout with TypeScript and Vite. The existing Node packages are in the outer workspace's `node_modules`. Build with the Windows GNU Rust toolchain using MinGW and `PROTOC` from `C:\rtools45\x86_64-w64-mingw32.static.posix\bin`. The successful standalone command was `node ../node_modules/@tauri-apps/cli/tauri.js build --no-bundle --config .git/standalone-override.json`. The override disables the frontend pre-build command and updater artifacts. Copy `Amber.exe` and `WebView2Loader.dll` from `src-tauri\target\release` into a fresh numeric standalone folder, verify hashes, then tag the source commit.
