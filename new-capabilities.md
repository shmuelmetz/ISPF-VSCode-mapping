# IBM Z Open Editor capabilities with no ISPF Edit counterpart

The tables in [`primary-commands.md`](primary-commands.md) and
[`line-commands.md`](line-commands.md) map an *existing* ISPF Edit
command to its closest VS Code/Zowe equivalent. This file runs the
other direction: features IBM Z Open Editor provides that ISPF Edit
has no command for at all — not gaps in this project's tables, but
capabilities ISPF Edit's own design (a line-oriented, prefix-area/
command-line editor with no semantic understanding of the source it's
editing) never had room for. Source:
[`ZOpenEditorCodeChanges`](ISPF-VSCode-mapping.bib), language-agnostic
across COBOL, PL/I, HLASM, and REXX (the HLASM-specific subset of
these is also covered in
[`ZOpenEditorHLASM`](ISPF-VSCode-mapping.bib), already cited in the
other two tables).

Links verified 2026-09-07.

## Symbol-aware navigation and refactoring

All of these operate on the variable or paragraph/section name under
the cursor (double-click to select it, or right-click for the same
list as a context menu) — they require Z Open Editor's own language
awareness, which has no analog in ISPF Edit's plain-text model at all.

| Action | Shortcut | What it does |
|---|---|---|
| Go to Definition | `F12` | Jumps straight to where the symbol is defined, in the current file or a copybook/include |
| Peek Definition | `Alt+F12` | Shows the definition inline, in a popup, without navigating away from the current location |
| Find All References | `Alt+Shift+F12` | Lists every use of the symbol across the program (and its copybooks) — already cross-referenced against ISPF's FIND primary command in `primary-commands.md`, but the underlying capability belongs here |
| Peek References | `Shift+F12` | Same as Find All References, shown inline rather than in a separate panel |
| Change All Occurrences | `Ctrl+F2` | Renames every occurrence of the symbol at once, live in the editor — scoped to the actual identifier, unlike ISPF's CHANGE ALL, which is plain text substitution with no idea what a "symbol" is |
| Rename Symbol | `F2` | Formal rename-refactor: prompts for a new name, previews every affected location, applies them together |
| Show Call Hierarchy | `Alt+Shift+H` | Shows every caller of a paragraph/procedure, and everything it calls in turn — a capability ISPF Edit has no equivalent for regardless of command, since it has no concept of call relationships at all |
| Go to Symbol | `Ctrl+Shift+O` | Already cross-referenced against ISPF's LOCATE primary command in `primary-commands.md`; listed here too since it's part of the same symbol-aware family |

## Copybook/include preview

Hovering the mouse over a name in a COBOL/HLASM `COPY` statement or a
PL/I/REXX `%INCLUDE` statement shows that file's contents in a popup,
without leaving the file being edited. `Ctrl+Click` (`Cmd+Click` on
Mac) opens it in a separate editor tab instead. Requires the copybook
paths to be declared in a ZApp property group so Z Open Editor can
resolve the reference. ISPF Edit has nothing resembling this — the
closest available action is leaving the file entirely (via LOCATE,
EDIT, or BROWSE on the include member) and returning afterward.

## Outline view

A tree view of the program's structure (division/section headings in
COBOL, procedures, includes) that expands/collapses, sorts by
Position/Name/Type, and auto-selects the node under the cursor as you
move through the file. Opened/searched with `Ctrl+Shift+O`. ISPF Edit
has no structural view of a program at all — its closest tool,
`M` (MOVE)/`LOCATE` line-number or label navigation, requires already
knowing where you're going.

## Real-time syntax checking

Unrecognized statements, expressions, misspelled reserved words, and
unknown variable names are underlined in red as you type, collected in
VS Code's Problems view (double-click an entry to jump to it). ISPF
Edit has no equivalent: syntax errors surface only at compile time,
not while editing.
