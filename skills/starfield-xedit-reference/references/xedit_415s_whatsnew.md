# What's New in xEdit 4.1.5s - Complete Reference

- **Release Date & Tag:** `2026-11-20` (GitHub `TES5Edit/TES5Edit` `dev-4.1.6`, tag `xedit-4.1.5s`, commit `0df45f4654260c90dd324e23cc3ceac07fd6d3a1`)
- **Shipped 64-bit Executables (Build `s425/rel`, 2026-11-20, native x64 without `64` suffix):**
  - `xSFEdit.exe` (`45,075,456` B; `+115,200` B vs `4.1.5r Hotfix 2`)
  - `xFOEdit.exe` (`45,112,832` B; `+115,712` B)
  - `xTESEdit.exe` (`45,072,384` B; `+115,200` B)
  - `xDump.exe` (`23,724,544` B; `+87,552` B)
  - `BSArchPro.exe` (`28,137,472` B; `+122,368` B)
  - `BSArch.exe` (`BSArch v1.1 x64`, `6,717,440` B; `+46,080` B)
  - `Sniff.exe` (`9,477,632` B; `-512` B)

---

## Improvements

- **Formatted What's New Tab (`8bfa112`, `542c7d2f`):** The What's New tab shows notes with their formatting — code in a monospaced font on a shaded box, a rule under main headings, italics, strike-through, links, and nested and numbered lists — in colors taken from the active light or dark theme.
- **Vampyre Imaging Library Update (`0cae85c`):** Updated from upstream; LOD textures generated with it differ in their bytes from earlier versions.

---

## Bugfixes

- **BSArchPro Startup Fix (`be6d2b4f`):** `BSArchPro.exe` no longer shows an error at startup when restoring its previous session's file list (`assets.json`): trailing zero bytes saved by earlier versions are ignored, and lists are now saved without them.
- **PLYR Group Protection (`548dc3d`):** Remove is no longer offered for a plugin's Player Reference (`PLYR`) group while it holds a record (the record cannot be removed on its own, and removing the group previously removed it anyway).
- **Refused Persistent / Visible When Distant Rollback (`30e26e20`):** Setting Persistent or Visible When Distant on a reference whose position names no cell is refused without leaving the flag changed.
- **Cleanup Injected Improvements (`3d00bf9`, `1dbfd6d`):**
  - No longer asks to add masters that only a skipped record would need (when the target already holds its own override of that record).
  - **Starfield:** No longer removes a record's injected references when the record cannot be copied into the injecting plugin (such as a record holding Reflection); the record is left as it was and reported as not cleaned.
- **Starfield Reflection & Uncopyable Reference Protections (`00b2d919`, `714d9ce6`):**
  - Copying a placed reference that cannot be copied (such as one holding Reflection) no longer leaves an override of its cell (or worldspace for exterior references) in the target plugin; nothing is added, and the message names the reference and target plugin.
  - Copying data that contains Reflection (such as a component's Houdini Data) into a record that does not hold it yet (via Copy multiple rows to selected records or `wbCopyElementToRecord`) is refused cleanly with a message instead of failing with an assertion error or adding an empty component.
- **Alternative Field Layout Copy (`4dede4ce`):** Copying a value into a record holding the same field in its other union layout (such as Skyrim water current velocities) now writes it into the record instead of failing with an assertion or returning a detached element to scripts.
- **Starfield Ship Weapon Slots 1–3 (`467fa09`):** A ship's Weapon Slot 1–3 shows the blueprint part it names again instead of only its number (`Component Data - Blue Print Components\BUO4 - Blue Print Components`).
- **High-DPI List Scaling (`ee216df`):** Lists no longer grow past their window's edge when Windows rescales a window after creation (e.g., Module Selection list covering the OK button at `150%` display scaling).
- **Master Prompts & Reference Copying (`20a7644`, `e60cd5e`, `96c4f73`):**
  - Copy multiple rows to selected records and spreadsheet cell drops now prompt to add required masters (instead of writing null references or nothing). A record dropped onto a View tab field prompts only for the defining plugin, not all masters its own contents need.
  - Copying a value naming an unresolved record now prompts to add that master instead of keeping the old value or dropping list entries with a null entry.
  - Condition parameters, comparison globals, and union reference fields (including Starfield traversals) are copied as-is when Check for Errors reports the reference as unresolved, wrong type, or disallowed null, preventing Starfield traversals from pointing into a different master.
- **In-Place Edit Recovery (`8b1181e8`):** Typing an invalid value into a field in place (e.g., letters into a number on the View tab) shows the error, closes the edit unchanged, and allows editing again instead of locking the view or leaving a dropdown stuck on screen.
- **Morrowind (`TES3`) Fixes (`4dc6b988`, `b8cbd360`):** Records deleted with a `DELE` subrecord show as deleted; Filter persistence options ("Only persistent" and "only possible unnecessary persistent") and Scaled Actors work; Filter by base record signature keeps references in top-level groups before the first cell.

---

## Scripting (`JvInterpreter`)

- **PLYR Protection (`548dc3d`):** Scripts can no longer remove a `PLYR` record via its group (`RemoveElement`, `RemoveByIndex`) or by removing the group itself (`Remove`, `RemoveElement`, `RemoveByIndex`).
- **TES4 File Header Protection (`6de5c91`):** Checked script editing functions refuse to delete a plugin's file header, change its signature, assign/copy into it (`ElementAssign`, `TemplateAssign`, `wbCopyElementToRecord`), assign a whole plugin (`ElementAssign`), reverse/reset it, attach elements (`AddElement`/`InsertElement`), insert before it, add masters outside master functions while master editing is off, or remove protected header parts (`HEDR`, Author, Interior Cell Count, masters while master editing is off); setting the deleted flag on a non-deleted file header no longer deletes it.
- **No Re-Parenting (`6de5c91`):** `AddElement` and `InsertElement` refuse an element that still belongs to another container.
- **Element Removal & Index Alignment (`5830179`, `591b3a8`):**
  - `RemoveElement` and `RemoveByIndex` on direct container elements match `Remove`: array subrecord count fields (such as `KSIZ` for `KWDA`) are reset to `0`, and removals persist on save (including `RemoveByIndex(..., False)`). `Remove` on an array subrecord such as `KWDA` on a loaded record also resets its count field to `0`.
  - `RemoveElement` and `RemoveByIndex` by index remove the exact entry `ElementByIndex` returns (fixing mismatches in sorted lists like keywords); `IndexOf` now matches `ElementByIndex`.
- **Flag Element Stability (`474e6c6`, `95b7971`):** Held flag elements no longer raise access violations when read after being cleared (reads as cleared and non-editable) or after a sibling flag in the same value changes.
- **Alternative Union Layout Copying (`43652b99`):** `wbCopyElementToRecord` and `wbCopyElementToFile` can copy elements at or below alternative union layouts (land texture layers, quest aliases, scene action type-specific data, Morrowind NPC packages, Starfield component data); mismatched type alternatives and Starfield Reflection data are refused with a message.
- **Starfield Traversal Safety (`e69ea14`):** Copying a Starfield cell or reference in a script without first adding required masters (`wbCopyElementToFile` without `AddRequiredElementMasters`) leaves a missing-master traversal null with an `"Error assigning"` message instead of pointing into a different master.
