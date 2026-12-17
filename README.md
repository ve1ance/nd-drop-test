# Test 1 – Can an Outlook add-in task pane receive a drag payload from Chrome?

## Files
| File | Purpose |
|---|---|
| `drag-source.html` | Simulates NetDocuments: 5 draggable items with different data formats |
| `taskpane.html` | Diagnostic add-in pane: logs every drag/drop event and all data received, via both HTML5 DnD and Office `DragAndDropEvent` |
| `manifest.xml` | Add-in manifest (compose mode, pinnable task pane) |
| `icon-*.png` | Add-in icons |

All test data is fake (IDs start with `NDTEST`). No NetDocuments access, no login, no data sent anywhere.

## 1. Host the files (HTTPS required) – ~10 min
Easiest: GitHub Pages.
1. Create a public repo, e.g. `nd-drop-test`, and upload all files to the root.
2. Settings → Pages → Deploy from branch `main` / root.
3. URL becomes `https://<account>.github.io/nd-drop-test`.
4. In `manifest.xml`, find/replace `https://YOUR-HOST` with that URL (no trailing slash). Commit.
5. Check `https://<account>.github.io/nd-drop-test/taskpane.html` loads in a browser.

(Any HTTPS static host works, e.g. Azure Static Web Apps.)

## 2. Sideload the add-in – ~5 min
1. Open Outlook on the web → go to `https://aka.ms/olksideload`.
2. My add-ins → Custom add-ins → Add a custom add-in → Add from file → `manifest.xml`.
3. It appears in classic Outlook and new Outlook for the same mailbox (may take a few minutes / restart).
   If sideloading is blocked by tenant policy, ask the M365 admin to allow it or deploy centrally to you only.

## 3. Run the test
In each client: New email (and also a Reply) → open **ND Drop Test** from the ribbon/Apps → pin the pane.
Open `drag-source.html` (hosted URL, or local file) in Chrome. Drag items A–E into the dashed drop zone.

**Clients and window arrangements:**
| # | Client | Arrangement |
|---|---|---|
| 1 | Outlook on the web (Chrome) | Source in a **separate Chrome window**, side by side |
| 2 | Outlook on the web (Chrome) | Source in **another tab** of the same window (drag onto tab, wait, then into pane) |
| 3 | Outlook on the web (Edge) | Source in Chrome (cross-browser) |
| 4 | New Outlook for Windows | Source in Chrome |
| 5 | Classic Outlook for Windows | Source in Chrome |
| 6 | Control | Drag a real file from Explorer into the pane (confirms pane accepts drops at all) |

Also try one drop onto the **email body** (not the pane) in each client and note what Outlook does natively.

## 4. Record results
After each run, click **Copy log** and paste into a text file named after the run (e.g. `run4-newoutlook-itemA.txt`).
Also note the `dragend dropEffect` shown in the source page log.

| Run | Item | Drop fired? (HTML5 / Office event) | Data types received | NDTEST payload visible? | Source dropEffect | Verdict |
|---|---|---|---|---|---|---|
| | | | | | | |

**Verdict colours in pane:** green = payload received (PASS) · yellow = files only · red = drop fired but no data. No verdict = drop never reached the pane.

## 5. How to read the outcome
- **PASS (any client):** document IDs can travel by drag → simple architecture works for that client.
- **Drop fires, no payload:** drop can be used as a *trigger*; IDs must come via another channel (Test 3).
- **Files only (yellow):** Office passes only files → combine with Chrome `DownloadURL` file drag (Test 4).
- **Nothing fires:** that client cannot use the drag approach.
