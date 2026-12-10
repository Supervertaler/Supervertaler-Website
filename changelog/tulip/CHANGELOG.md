# Changelog

Supervertaler Tulip is in development: it works, but it is not finished and has not been released.
Every change a translator would notice gets a line here. The shape matches the other Supervertaler
changelogs – one bold headline per bullet, a ★ on the things a release would be announced for.

## [0.1.1] – 2026-12-10

### Added

- ★ **A Status column for bilingual files.** When you open a Trados bilingual file (`.sdlxliff`) or a Phrase file (`.mxliff`), a new column between the target and the date shows how far each segment is. For Trados it uses the words of Studio's own editor: Not translated, Draft, Translated, Translation rejected, Translation approved, Sign-off rejected and Signed off. For Phrase it says Confirmed or Not confirmed. Under the status is where the translation came from: `TM 85%` for a match from a translation memory, `CM` for a context match, `PM` for a perfect match, `MT` for machine translation, `AP` for auto-propagated, and `locked` for a locked segment. Translation memories look as they did.
- **See how far along a file is, and filter on status.** A list at the top, **Any status**, gives every status in the file with its number of segments. Choose one to see only those segments. The same can be typed in the Anywhere box: `status:draft`, `status:not` for not translated, `status:locked`, `status:tm`. It combines with the other keywords, for example `status:draft by:USER1`.

### Changed

- **Clearing a filter keeps you on the unit you were on.** Filter until you have found a unit, click it, and click **Clear**: all units are shown again, with that one still selected and a few of the units before it above it, so you can read it among its neighbours. Until now the grid jumped back to the top. The same happens when you empty the filter boxes by hand.

## [0.1.0] – 2026-12-08

The first version: everything built between 3 and 8 December 2026.

### Added

- ★ **Open a translation memory and look at it straight away.** Tulip opens a TMX file or a Trados Studio translation memory (`.sdltm`) into a grid of source and target, with the date and the user of each unit. The first rows are there at once and the rest arrive while you look, so the size of the file hardly matters: a memory of a million units opens in a few seconds and scrolls as smoothly as a small one. No project, no import, nothing to set up.
- ★ **Look inside a Trados package without opening Trados.** Open a project package (`.sdlppx`) or a return package (`.sdlrpx`) and Tulip shows one screen with what is in it: the project's name, languages and dates, its files, and its translation memories. For each memory it says plainly whether it is in the package, or whether the project only refers to it. Double-click a memory or a file to look inside it; a button leads back to the overview.
- ★ **Open Trados bilingual files (`.sdlxliff`).** One row per segment, source and target, with the date and user where Studio recorded them. Tags are shown as short markers. Text that a tracked change deleted is left out, so each row reads as the text now stands. Read-only.
- ★ **Open Phrase bilingual files (`.mxliff`).** One row per segment, with the date and the name of the user. Tags are shown as Phrase's own editor shows them. Read-only.
- ★ **Filter while you type.** Three boxes stand above the grid: one above the source, one above the target, and one called Anywhere that looks in both. Fill in more than one and a unit must match them all. What was found is marked in yellow in the rows. Capitals, accents written in two different ways and the different kinds of space do not get in the way. A tick box turns what you type into a regular expression.
- **Filter on who and when.** Lists of the users who changed or created units, each with its number of units, and two date boxes narrow the rows down further. The same can be typed as keywords in the Anywhere box, for example `by:USER1 changed>2025-06 valve`, and combined freely.
- **Edit a TMX file.** Double-click a source or target cell, or press F2 or Enter, to change its text. Ctrl+Z takes an edit back, and Ctrl+S saves. Saving keeps a backup of the file as it was, and leaves everything Tulip did not change exactly as it was in the file. Trados memories, bilingual files and packages are read-only.
- **Unpack a Trados package to a folder.** A button on the package overview, an entry in the File menu, and **Unpack with Tulip** in the right-click menu in Windows put the package's folders and files in a folder beside it, named after it. No more renaming the package to `.zip` first.
- **View in Tulip in the right-click menu.** The installer adds **View in Tulip** for Trados packages, Trados bilingual files and Phrase files, and offers Tulip under "Open with" for TMX files and Trados memories. A double-click on a package or a bilingual file stays with the program that has it now.
- **The languages by name.** The columns are headed with the file's own languages, such as "Dutch (Netherlands) – source", instead of just source and target.
- **Larger or smaller text in the rows.** A+ and A− at the top right, Ctrl and the mouse wheel, Ctrl+plus and Ctrl+minus, or a pinch on a touchpad.
- **Sized for your screen.** Text and window follow the display scaling of the screen Tulip is on, also when you move it to another screen. Tulip opens where you last closed it.
- **Help where you need it.** The Help menu, F1 and the "?" buttons open Tulip's pages on docs.supervertaler.com.
- **An installer that needs no administrator rights.** It installs for your own Windows account, and adds a Start menu entry.
- **Damaged files still show what they can.** A file that is cut off or damaged part-way shows the units before the fault and says where it stopped. A file Tulip cannot read at all gets a message that says why.
