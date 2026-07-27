# Polish-German Programmers Keyboard Layout for Windows

A Windows keyboard layout that combines Microsoft's official **Polish (Programmers)** and **German Extended (E2)** layouts into a single QWERTY layout. Created by [honey181](https://github.com/honey181).

---

## Overview

If you write code, speak German, and type in Polish, constantly switching keyboard layouts in Windows can be frustrating. 

This layout lets you type standard US QWERTY for programming, while giving you instant access to all Polish diacritics and German umlauts using the **Right Alt (`AltGr`)** key—without ever needing to switch layouts in the taskbar.

---

## Quick Reference

### Polish Characters (`AltGr` + Key)
* `AltGr` + `A` ➔ **ą** (with Shift: **Ą**)
* `AltGr` + `C` ➔ **ć** (with Shift: **Ć**)
* `AltGr` + `E` ➔ **ę** (with Shift: **Ę**)
* `AltGr` + `L` ➔ **ł** (with Shift: **Ł**)
* `AltGr` + `N` ➔ **ń** (with Shift: **Ń**)
* `AltGr` + `O` ➔ **ó** (with Shift: **Ó**)
* `AltGr` + `S` ➔ **ś** (with Shift: **Ś**)
* `AltGr` + `X` ➔ **ź** (with Shift: **Ź**)
* `AltGr` + `Z` ➔ **ż** (with Shift: **Ż**)

### German Characters (`AltGr` + Key)
* `AltGr` + `'` (Apostrophe) ➔ **ä** (with Shift: **Ä**)
* `AltGr` + `;` (Semicolon) ➔ **ö** (with Shift: **Ö**)
* `AltGr` + `[` (Left Bracket) ➔ **ü** (with Shift: **Ü**)
* `AltGr` + `-` (Minus) ➔ **ß** (with Shift: **ẞ**)

*(Note: Caps Lock works natively for both Polish and German letters. For example, turning on Caps Lock and typing `AltGr` + `'` outputs uppercase `Ä`.)*

### Symbols & Typography
* `AltGr` + `4` ➔ **€** (Euro sign)
* `AltGr` + `,` (Comma) ➔ **»** (with Shift: **›**)
* `AltGr` + `.` (Period) ➔ **«** (with Shift: **‹**)
* `AltGr` + `]` ➔ **’** (Typographical apostrophe)
* `AltGr` + `\` ➔ **–** (En dash, with Shift: **—** Em dash)
* `AltGr` + `=` ➔ **×** (Multiplication, with Shift: **÷** Division)

### Frequently Used Dead Keys
* `AltGr` + `2` ➔ **¨** (Umlaut / Diaeresis dead key)
* `AltGr` + `3` ➔ **§** (Section sign, with Shift: **˝** Double acute dead key)
* `AltGr` + `6` ➔ **¯** (Macron dead key, with Shift: **^** Circumflex dead key)
* `AltGr` + `~` ➔ **´** (Acute dead key, with Shift: **˜** Tilde dead key)

---

## How to Install

1. Go to the [Releases](../../releases) tab and download the latest **Installer ZIP**.
2. Extract the ZIP file and run **`setup.exe`**.
3. Sign out and sign back in to Windows (or restart your PC) to register the new keyboard driver.
4. Go to Windows **Settings ➔ Time & Language ➔ Language & Region**.
5. Click `...` next to your preferred language (English, German, or Polish) and select **Language options**.
6. Under **Keyboards**, click **Add a keyboard** and choose **Polish (Programmers) - German Extended (E2)**.

---

## Building from Source

If you want to edit or compile the `.klc` source file yourself:
1. Download and install [Microsoft Keyboard Layout Creator (MSKLC) 1.4](https://www.microsoft.com/en-us/download/details.aspx?id=102134).
2. Open MSKLC, select **File ➔ Load Source File**, and open `Polish-German Programmers v4.klc`.
3. To generate the installer package, select **Project ➔ Build DLL and Setup Package**.

---

## License

MIT License © 2026 [honey181](https://github.com/honey181)
