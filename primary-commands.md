# ISPF Edit primary commands → VS Code / Zowe Explorer equivalents

Left column is the complete "Edit primary command summary" from the
z/OS ISPF Edit and Edit Macros manual (`SC19362170` in
[`ISPF-VSCode-mapping.bib`](ISPF-VSCode-mapping.bib)) — the same list
used in [shmuelmetz/ISPF-IDz-mapping](https://github.com/shmuelmetz/ISPF-IDz-mapping).
Right column draws from three different sources with three different
scopes, noted per row: generic VS Code keybindings (`VSCodeKeys`),
IBM Z Open Editor's HLASM-aware features (`ZOpenEditorHLASM`), and
Zowe Explorer's dataset/job actions (`ZoweExplorer`, `ZoweSubmitJCL`).
Blank means none of the three sources documents an equivalent — not
proof one doesn't exist.

Links verified 2026-09-04.

| ISPF command | VS Code / Zowe equivalent | Notes |
|---|---|---|
| CHANGE | Replace (`Ctrl+H`) | Generic VS Code |
| COPY | Copy (`Ctrl+C`) | Generic VS Code |
| CUT | Cut (`Ctrl+X`) | Generic VS Code; single system clipboard, not ISPF's named clipboards |
| DELETE | `Delete` on a selection, or Delete Line (`Ctrl+Shift+K`) | Generic VS Code |
| END | Save (`Ctrl+S`) | Generic VS Code |
| EXCLUDE | Fold (`Ctrl+Shift+[`) | Generic VS Code command; Z Open Editor decides what's foldable in HLASM (comments, macros, structured blocks) |
| FIND | Find (`Ctrl+F`); Find All References (`Alt+Shift+F12`) | Ctrl+F is generic VS Code; Find All References is HLASM-aware via Z Open Editor |
| HILITE | Syntax highlighting | Always on; HLASM-aware via Z Open Editor, not a toggle the way ISPF's HILITE primary command is |
| LOCATE | Go to Line (`Ctrl+G`); Go to Symbol (`Ctrl+Shift+O`) | Ctrl+G is generic VS Code; Go to Symbol is HLASM-aware via Z Open Editor |
| MOVE | Cut (`Ctrl+X`) then Paste (`Ctrl+V`) | Generic VS Code |
| PASTE | Paste (`Ctrl+V`) | Generic VS Code |
| REPLACE | Save (`Ctrl+S`) on a member already opened from Zowe Explorer | Writes back to the same existing member, matching REPLACE's semantics reasonably well |
| RFIND | Find Next (`F3`) | Generic VS Code |
| SAVE | Save (`Ctrl+S`) | Generic VS Code |
| SUBMIT | Zowe Explorer: right-click a JCL member → **Submit Job** | No default keybinding; see `ZoweSubmitJCL` |
| UNDO | Undo (`Ctrl+Z`) | Generic VS Code |

All other ISPF primary commands (AUTOLIST, AUTONUM, AUTOSAVE¹, BOUNDS,
BROWSE, BUILTIN, CANCEL, CAPS, COMPARE, CREATE, DEFINE, EDIT, EDITSET,
FLIP, HEX, HIDE, IMACRO, LEVEL, MODEL, NONUMBER, NOTES, NULLS, NUMBER,
PACK, PRESERVE, PROFILE, RCHANGE, RECOVERY, RENUM, RESET, RMACRO,
SETUNDO, SORT, STATS, TABS, UNNUMBER, VERSION, VIEW) have no confirmed
equivalent.

¹ VS Code does have its own `files.autoSave` setting (File menu → Auto
Save), but it's a standing preference, not a command invoked per edit
session the way ISPF's AUTOSAVE primary command is — left blank as not
a clean equivalent rather than a missing one.
