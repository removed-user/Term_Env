### Terminfo & Termcap Conversion Binaries

The four standard `ncurses` utilities involved in converting between `terminfo` and `termcap` are actually just **two underlying programs** (`tic` and `infocmp`) paired with two convenience symlinks (`captoinfo` and `infotocap`).

| Binary | Underlying Tool | Primary Input → Output | TL;DR |
| :--- | :--- | :--- | :--- |
| **`tic`** | `tic` (Standalone) | Source text → Compiled binary | **The Compiler.** Reads either terminfo or termcap source text and compiles it into binary terminfo database files. |
| **`infocmp`** | `infocmp` (Standalone) | Compiled binary → Source text | **The Decompiler.** Reads compiled terminfo binaries from your system and prints them back out as terminfo or termcap text. |
| **`captoinfo`** | Symlink to `tic -I` | Termcap text → Terminfo text | **Termcap-to-Terminfo Translator.** Reads a legacy termcap source file and outputs clean terminfo source text without compiling it. |
| **`infotocap`** | Symlink to `tic -C` | Terminfo text → Termcap text | **Terminfo-to-Termcap Translator.** Reads a terminfo source file and outputs legacy termcap source text (dropping or commenting out incompatible features). |

#### How They Fit Together
* **Working with source text files?** Use `tic` (and its aliases `captoinfo` / `infotocap`). They parse raw text files and either translate the syntax between formats or compile it into the binary database (`~/.terminfo` or `/usr/share/terminfo`).
* **Working with already-installed terminals?** Use `infocmp`. It looks up compiled entries by `$TERM` name in your system's database, decompiles them, and lets you inspect, diff, or export them as source text.
