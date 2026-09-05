# ISPF Edit line commands → VS Code / Zowe Explorer equivalents

Left column is the complete "Line command summary" from the z/OS ISPF
Edit and Edit Macros manual (`SC19362170` in
[`ISPF-VSCode-mapping.bib`](ISPF-VSCode-mapping.bib)) — the same list
used in [shmuelmetz/ISPF-IDz-mapping](https://github.com/shmuelmetz/ISPF-IDz-mapping).
Right column draws from generic VS Code keybindings (`VSCodeKeys`) and
IBM Z Open Editor's HLASM-aware features (`ZOpenEditorHLASM`). As with
the primary-commands table, blank means neither source documents an
equivalent, not that one is confirmed absent.

Links verified 2026-09-04.

| ISPF command | VS Code equivalent | Notes |
|---|---|---|
| ( | Outdent (`Shift+Tab`) | Shifts by one indent unit, not a specific character count the way ISPF's `(`*n* does |
| ) | Indent (`Tab`) | Same caveat |
| < | Outdent (`Shift+Tab`) | Same caveat |
| > | Indent (`Tab`) | Same caveat |
| C, CC | Copy (`Ctrl+C`) on a selection | Generic VS Code |
| D, DD | `Delete` on a selection, or Delete Line (`Ctrl+Shift+K`) | Generic VS Code |
| F | Unfold (`Ctrl+Shift+]`) | Loose match: VS Code unfolds the whole region, not just the first line the way ISPF's F does |
| I | Position cursor, press `Enter` | Not a discrete command, just ordinary text entry |
| L | Unfold (`Ctrl+Shift+]`) | Same caveat as F |
| M, MM | Cut (`Ctrl+X`) then Paste (`Ctrl+V`) | Generic VS Code |
| R, RR | Copy Line Down (`Shift+Alt+Down`) | Duplicates the line(s) in place, matching R's "repeat" semantics |
| X, XX | Fold (`Ctrl+Shift+[`) | Generic VS Code command; Z Open Editor decides what's foldable in HLASM |

All other ISPF line commands (A/AK, B/BK, BOUNDS, COLS, LC/LCC¹,
MASK, MD, O/OK, S, TABS, TE, TF, TS, UC/UCC¹) have no confirmed
equivalent.

¹ VS Code does have `editor.action.transformToUppercase` and
`transformToLowercase` commands (Command Palette only), but neither
has a default keybinding, unlike every other row in this table — left
blank rather than implying a keystroke that doesn't exist.
