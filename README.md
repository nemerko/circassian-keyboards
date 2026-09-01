**English** · [Türkçe](README.tr.md) · [Русский](README.ru.md)

# Adyghe & Kabardian (ady, kbd) Keyboards

**Cyrillic keyboard layout for Adyghe (`ady`) and Kabardian (`kbd`).**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22216981.svg)](https://doi.org/10.5281/zenodo.22216981)

Current version: **1.2.1** (22 August 2026) — Windows

A macOS build is in preparation; see [macOS](#macos).

---

## Why this layout?

The **palochka** is the most distinctive letter of the Circassian writing system. It is not
on the standard Russian keyboard, and it is absent from Windows-1251, the code page Windows
uses for Russian. Writers therefore substitute characters that merely look like it — and the
code page contains **every one** of those look-alikes while lacking the palochka itself:

| Typed | Code point | In CP1251 | Result |
|---|---|---|---|
| `I` | U+0049 Latin capital I | yes | text is unsearchable, machines cannot process it |
| `l` | U+006C Latin small l | yes | same |
| `1` | U+0031 digit one | yes | same |
| `І` | U+0406 Ukrainian Cyrillic I | yes | same |
| **`Ӏ`** | **U+04C0 Cyrillic Letter Palochka** | **no** | ✅ correct |
| **`ӏ`** | **U+04CF Cyrillic Small Letter Palochka** | **no** | ✅ correct |

This layout produces the correct code points. Text typed with it can be found by search
engines, matches dictionary entries, and can be used as training data for language models.

---

## Installation

**In short:** download the package from [Releases](https://github.com/nemerko/circassian-keyboards/releases/latest), extract it, run `setup.exe`,
restart the computer, then pick **Russian → ady-kbd** from the language icon in the taskbar.

Detailed step-by-step instructions are in a single file, in **English, Turkish and Russian**
in that order: [`windows/INSTALL.txt`](windows/INSTALL.txt)

### Ready-made package

The installer files and the instructions are packaged together as
`Adyghe-Kabardian-Keyboard-Windows-v1.2.1.zip`, available from the
[Releases](https://github.com/nemerko/circassian-keyboards/releases/latest) page.

It contains `setup.exe`, the MSI packages, the DLLs and `INSTALL.txt`.

---

## The layout

The layout is based on the standard Russian ЙЦУКЕН arrangement, with two layers added on top.

**The palochka key** is `\`, immediately left of Enter (`OEM_5`).
Pressed alone it gives `ӏ`, with Shift `Ӏ`. Caps Lock treats this key as a letter.

**The apostrophe** (`'`) is on **Shift+2**.

**AltGr layer** — the marks that the Russian arrangement lacks but Turkish and English text
require:

| Key | AltGr | Key | AltGr |
|---|---|---|---|
| `1` | `>` | `2` | `£` |
| `3` | `#` | `4` | `$` |
| `5` | `½` | `6` | `&` |
| `7` | `{` | `8` | `[` |
| `9` | `]` | `0` | `}` |
| `-` | `\` | `=` | `\|` |
| `й` | `@` | `ц` | `"` |
| `у` | `€` | `к` | `₽` |
| `е` | `₺` | `х` | `` ` `` |
| `ъ` | `~` | `ё` | `<` |
| `\` | `/` | `я` | `«` |
| `ч` | `»` | | |

### Layer images

`images/` holds a key map for each layer:

| Image | Layer |
|---|---|
| [`ady-kbd-v1.2.1-base.jpg`](images/ady-kbd-v1.2.1-base.jpg) | Base |
| [`ady-kbd-v1.2.1-shift.jpg`](images/ady-kbd-v1.2.1-shift.jpg) | Shift |
| [`ady-kbd-v1.2.1-capslock.jpg`](images/ady-kbd-v1.2.1-capslock.jpg) | Caps Lock |
| [`ady-kbd-v1.2.1-altgr.jpg`](images/ady-kbd-v1.2.1-altgr.jpg) | AltGr |
| [`ady-kbd-v1.2.1-ctrl.jpg`](images/ady-kbd-v1.2.1-ctrl.jpg) | Ctrl |

---

## Source file

The layout's single source of truth is one text file, edited with the Microsoft Keyboard
Layout Creator (MSKLC):

```
windows/source/ady-kbd-keyboard-v1.2.1.klc
```

The installer packages (`.msi`, `.dll`, `setup.exe`) are generated from that file with MSKLC.
Anyone wishing to modify the layout should start there.

---

## Version history

Versioning follows [Semantic Versioning](https://semver.org/).

### 1.2.1 — 22 August 2026 *(current)*

The first release published from this repository. Earlier versions were distributed only
through the author's personal website.

- Apostrophe `'` (U+0027) moved from AltGr+ц to **Shift+2**
- Quotation mark `"` (U+0022) moved from Shift+2 to **AltGr+ц**
- Fixed the misspelling `Adgyhe` in the keyboard definition
- Removed a stray hyphen from the keyboard name (`ady-kbd-` → `ady-kbd`)

### 1.2 — 27 June 2025
- `'` (U+0027) added at AltGr+ц
- `` ` `` (U+0060) added at AltGr+х

### 1.1 — 6 October 2019
- `«` (U+00AB) added at AltGr+я
- `»` (U+00BB) added at AltGr+ч

### 1.0 — 4 July 2018
First release, distributed as an appendix to the author's master's thesis.

Full record: [CHANGELOG.md](CHANGELOG.md).

Only the current version's installer files are kept in the repository.

---

## Supported systems

Tested on Windows 7, 8, 10 and 11. It is expected to work on older releases (XP, Vista) but
has not been tested there. Separate MSI packages are provided for the i386, amd64, ia64 and
wow64 architectures.

---

## macOS

A macOS build was published once, in 2018, as part of the master's thesis appendix. The
characters added to the Windows layout in later versions were never carried over to it, and
the two platforms drifted apart.

For 1.2.1 the macOS layout was rebuilt and aligned key for key with the Windows source.
Testing, however, surfaced macOS-specific problems that are not yet resolved. Rather than
ship an unfinished package, we prefer to complete the work; the macOS build will be added to
this repository as a separate release once it is ready.

If you use a Mac and would like to help with testing, please open an issue.

---

## Known limitation: language registration

On Windows this layout appears in the keyboard list **under Russian** — not under Adyghe or
Kabardian.

The cause lies in the operating system, not in the tool. The Microsoft Keyboard Layout
Creator only allows a layout to be assigned a language that already exists in the Windows
locale database. Adyghe and Kabardian are not in that database, so the layout had to be
registered under the `ru-RU` locale. That choice also fixes the default code page to
Windows-1251, which does not contain the palochka. Because the layout emits Unicode, this
does not prevent the palochka from being typed; it can only cause trouble in very old
applications that do not support Unicode.

**After installing, look for the keyboard under the Russian language.**

The lasting fix is for the languages to enter the operating systems' locale lists at the
source. Adyghe and Kabardian have been added to the Unicode CLDR repository and are expected
to ship with CLDR 49.

That is a necessary step, but not a sufficient one. CLDR is the Unicode Consortium's data
repository; Windows maintains its own NLS locale database and updates it on its own schedule.
Once `ady` and `kbd` appear in the Windows locale list, the layout can be rebuilt with
`ady-RU` in place of `ru-RU`, and it will then be listed under its own language. Until that
happens, `ru-RU` is the only value the tool accepts.

A Windows-specific workaround would be to define a supplemental locale with the Microsoft
Locale Builder. That path was not taken: supplemental locales do not receive a real language
identifier, they must be installed separately on every machine where they are used, and they
work on only one operating-system family.

---

## Contributing

Bug reports and suggestions are welcome as issues. The following are especially useful:

- Installation results on different Windows versions
- Reports of missing or misplaced characters
- macOS testing
- Requests for other platforms (Linux, Android, iOS)

---

## Citation

This release is archived on Zenodo and has a DOI:

- **Concept DOI** — always resolves to the latest version:
  [10.5281/zenodo.22216981](https://doi.org/10.5281/zenodo.22216981)
- **Version 1.2.1**: [10.5281/zenodo.22216982](https://doi.org/10.5281/zenodo.22216982)

Machine-readable metadata is in [CITATION.cff](CITATION.cff); GitHub's
"Cite this repository" button reads it.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — you may use, adapt,
redistribute and commercially exploit this work; attribution is the only condition.

---

Created by **M. Uğur Nemlioğlu** · [nemerko.org](https://www.nemerko.org/) ·
ORCID [0000-0002-1969-2356](https://orcid.org/0000-0002-1969-2356)
