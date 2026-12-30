# ISPF-VSCode-mapping

Tables of Visual Studio Code / Zowe Explorer equivalents to ISPF/PDF
EDIT primary and line commands, parsed from the IBM reference manuals.

## Background

Editing mainframe source in VS Code involves two separate, cooperating
extensions, neither of which is itself a reimplementation of ISPF:

- **[Zowe Explorer](https://docs.zowe.org/stable/getting-started/user-roadmap-zowe-explorer/)**
  is a tree-view explorer for z/OS data sets, USS files, and jobs —
  roughly analogous to ISPF's dataset list utility (3.4), not to ISPF
  Edit. It doesn't edit text itself; opening a member from its tree
  opens it in VS Code's own editor.
- **[IBM Z Open Editor](https://ibm.github.io/zopeneditor-about/)** is
  a free VS Code extension adding COBOL, PL/I, HLASM, REXX, and JCL
  language awareness (content assist, an outline view, syntax
  checking) on top of VS Code's generic editor — the same role LPEX
  and the HLASM Editor play inside IDz, covered in
  [shmuelmetz/ISPF-IDz-mapping](https://github.com/shmuelmetz/ISPF-IDz-mapping).

Like that project's `hlasm-editor.md`, most rows below map an ISPF
*command* to a generic VS Code *keybinding* rather than to another
discrete command, since VS Code's interaction model (menus, command
palette, keybindings) has nothing resembling ISPF's prefix-area/
command-line model. Where a row is HLASM-specific rather than generic
VS Code, the Notes column says so.

## Contents

- [`primary-commands.md`](primary-commands.md) — all 54 ISPF Edit
  primary commands, with VS Code/Zowe equivalents where confirmed
- [`line-commands.md`](line-commands.md) — all 28 ISPF Edit line
  commands, with VS Code equivalents where confirmed
- [`new-capabilities.md`](new-capabilities.md) — the other direction:
  Z Open Editor features (symbol-aware navigation/refactoring,
  copybook preview, outline view, real-time syntax checking) that
  ISPF Edit has no command for at all
- `ISPF-VSCode-mapping.bib` — bibliography for the reference sources used

## Sources

Links verified 2026-09-07.

| Key | Document |
|-----|----------|
| `VSCodeKeys` | [VS Code: Default Keyboard Shortcuts Reference](https://code.visualstudio.com/docs/reference/default-keybindings) |
| `ZOpenEditorOverview` | [IBM Z Open Editor](https://ibm.github.io/zopeneditor-about/) |
| `ZOpenEditorCodeChanges` | [Key editing features](https://ibm.github.io/zopeneditor-about/Docs/editor_codechanges.html) |
| `ZOpenEditorHLASM` | [Making High Level Assembler code changes](https://ibm.github.io/zopeneditor-about/Docs/editor_codechanges_hlasm.html) |
| `ZoweExplorer` | [Zowe Explorer for Visual Studio Code](https://docs.zowe.org/stable/getting-started/user-roadmap-zowe-explorer/) |
| `ZoweSubmitJCL` | [Submitting JCL to compile, link, and run jobs](https://ibm.github.io/zopeneditor-about/Docs/zowe_submitjcl.html) |
| `SC19362170` | [z/OS 3.2 ISPF Edit and Edit Macros (PDF, SC19-3621-70)](https://www.ibm.com/docs/en/SSLTBW_3.2.0/pdf/f54em00_v3r2.pdf) |

## Status

Command tables complete for the commands each source documents.
**2026-09-07**: added `new-capabilities.md`, covering Z Open Editor's
own commands with no ISPF counterpart at all (Go to Definition, Peek
Definition/References, Change All Occurrences, Rename Symbol, Show
Call Hierarchy, copybook hover-preview, outline view, real-time syntax
checking — genuinely new capabilities, not omissions from the other
two tables). Not yet done: Zowe Explorer's dataset-utility-level
actions (allocate, rename, copy datasets), which belong against ISPF's
3.4 dataset list commands rather than ISPF Edit.

[MANUALS.md](MANUALS.md) lists the reference manuals this project is read against, each with its local path and a URL to fetch it from.
