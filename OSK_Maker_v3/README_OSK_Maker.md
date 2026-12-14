# OSK Maker v3

Design your own on-screen keyboard, then export it as a standalone `.ahk` script or a compiled `.exe`, so the keyboard fits you and not the other way around.

Made by Dani. Dani is *mozgássérült* (mobility-impaired) and builds accessibility tools where game and software companies don't.

Requires **AutoHotkey v2** on Windows. To make `.exe` files you also need the Ahk2Exe compiler (install AutoHotkey v2 with the compiler option).

---

## AI notice

This program was written with the help of an AI (Claude, by Anthropic). The code was checked by reading it and with automatic syntax checks, but it was not run on a real Windows machine by the AI, so it may contain bugs. Please test it before you rely on it. If something goes wrong, use the emergency killswitch hotkey (Ctrl+Alt+K by default) and report the error message.

---

## Quick start

1. Run `OSK_Makerv3.ahk`.
2. Pick a **Preset** (Blank, Math keyboard, Krita / drawing, Coding keyboard) and click **Load Preset**, or add your own keys.
3. Click **Preview** to try the keyboard.
4. Click **Generate .ahk...** or **Generate .exe...** to export it.

The keyboard you export never takes focus. It types into whatever window you were using before you clicked it.

---

## The editor

| Part | What it does |
|---|---|
| **Preset** | Starts from a ready-made layout. |
| **Open / Save layout** | Loads and saves a `.osk` layout file (see below). |
| **Key list** | Every key, with its tab, row, label, type and action. |
| **Tab / Row / Label / Type / Action** | Fields for the key you are adding or editing. |
| **Add / Update / Delete / Up / Down** | Edit the list and change the order. |
| **Settings box** | Title, background colour, font size, transparency, width %, height, hover delay, the option checkboxes and the hotkey boxes. |
| **Preview, Generate .ahk, Generate .exe** | Try it, then export it. |
| **Language** | English or Magyar. The choice is remembered in `OSK_Maker.ini` next to the script. |
| **About** | Information about OSK Maker. |

### Key types

- **Text** types the action text exactly as written. Good for symbols and words (`π`, `≤`, `return `).
- **Send** uses AutoHotkey `Send` syntax: `z`, `^c`, `{BackSpace}`, `{Esc}`. The sticky Ctrl, Shift and Alt buttons apply to Send keys.
- **Snippet** (new in v3) types the text and then puts the cursor where `<CURSOR>` is. For example, `if (<CURSOR>) {}` types `if () {}` with the cursor between the brackets. This is easier than the `{Left}` trick with Send.
- **Hold** is a press-and-hold toggle, such as `Space` or `Ctrl+Space`. Press once to hold, press again to release. Held keys are always released when the keyboard closes.

---

## Tabs (new in v3)

Every key has a **Tab**. The keyboard shows one tab at a time, with a tab bar above the keys.

- Keys with the same **Tab** and **Row** share a row. Rows are counted separately in each tab.
- Leave the Tab box empty and the key goes on the tab called **Main**. A layout with only one tab has no tab bar, so older layouts look exactly as before.
- The Tab box offers the tab names already in the layout. To make a new tab, type a new name.
- The tab named **`*`** is special: its keys are shown on **every** tab as a pinned row under the tab bar, so keys like Enter, Backspace and the arrows are always within reach.
- If there are too many tabs for the width, **◀ ▶** arrows scroll the tab bar.
- With hover mode on, hovering over a tab switches to it.

---

## Keyboard options (Settings box)

| Option | What it does in the exported keyboard |
|---|---|
| **Sticky Ctrl/Shift/Alt** | Adds Ctrl, Shift and Alt toggle buttons to the top bar. |
| **Hover button** | Adds a dwell-to-click mode: hold the mouse over a key to press it. |
| **Show the About button on the keyboard** | Adds an About button to the top bar. |
| **Collapse / Expand button** | Shrinks the keyboard to its top bar, tab bar and pinned row, so you can see what you are typing. Click a tab, or the button again, to open it. The bottom edge stays where it was. |
| **Hotkeys + Hide button** | Turns on the global hotkeys, adds a **Hide** button, and shows a small **⌨ Open keyboard** button while the keyboard is hidden. |
| **Show/hide key, Collapse key, Killswitch** | The three hotkeys. Defaults: Ctrl+Alt+O, Ctrl+Alt+E and Ctrl+Alt+K. Click a box and press the keys you want. The killswitch can't be empty and no two hotkeys can match. |
| **HUD overlay** (new) | A small click-through overlay at the top of the screen showing the keyboard state (ON / MINI / HIDDEN), active modifiers and held keys, the last key pressed, and the killswitch hotkey. |
| **Settings window** (new) | Adds a **Settings** button to the exported keyboard. The person using the keyboard can then change the hotkeys, the transparency, the HUD, auto-collapse and the "Open keyboard" button, and open About, without the editor. The choices are saved in an `.ini` file next to the script or `.exe`, with the same name. |
| **Custom buttons tab** (new) | Adds a **Custom** tab where the person using the keyboard can add their own snippet buttons (**+ Add**, **− Remove**). Use `\n` for a new line and `<CURSOR>` for the cursor position. They are saved in the same `.ini` file. |
| **Auto-collapse after each key** (new) | The exported keyboard shrinks again after every key, so the code stays visible. Needs the Collapse button. The person using it can turn it on or off in the Settings window. |

When the exported keyboard closes by any route (the X, the killswitch, or a script error), it releases held keys and the Ctrl, Shift, Alt and Win keys.

---

## Presets

- **Math keyboard**: digits, operators, comparison signs, `√ π ∞ ∑ ∫ θ`, space and enter, plus a Greek row with **α β γ**.
- **Krita / drawing**: Krita shortcuts and pan, zoom and rotate hold keys, for one-handed drawing.
- **Coding keyboard**: the full coding keyboard with tabs. All the options above are on, except hover and About.
  - Pinned row on every tab: Tab, Enter, ⌫, Del, Esc, Space and the arrows.
  - **Letters**: letters and digits (the sticky Shift button makes capitals).
  - **Brackets**: single brackets and quotes, and pair buttons that put the cursor between them.
  - **Symbols**: operators such as `==`, `=>`, `&&`, `||`, `...`.
  - **Keywords**: common keywords for several languages.
  - **Snippets**: `if`, `for`, `def`, `class`, `function`, `log`, `print` and more, with the cursor placed inside.
  - **Keys**: navigation and editing keys (word jumps, select line, copy, paste, undo, save, find, comment, F-keys).
  - **Custom**: your own buttons, added while using the keyboard.

---

## Layout files (`.osk`)

A layout is a plain text file with tab-separated lines:

```
OSKLAYOUT<TAB>1
SET<TAB>title<TAB>Coding On-Screen Keyboard
SET<TAB>widthPct<TAB>70
KEY<TAB>1<TAB>Send<TAB>q<TAB>q<TAB>Letters
KEY<TAB>1<TAB>Snippet<TAB>()<TAB>(<CURSOR>)<TAB>Brackets
```

- `SET` lines hold the settings: `title`, `bg`, `fontSize`, `trans`, `widthPct`, `height`, `hoverDelay`, `sticky`, `hoverBtn`, `aboutBtn`, `collapseBtn`, `hotkeys`, `hkToggle`, `hkCollapse`, `hkKill`, `hud`, `settingsWin`, `customTab`, `autoCollapse`.
- `KEY` lines are: row, type (`Text`, `Send`, `Snippet` or `Hold`), label, action and tab. The tab is the sixth field and is optional.
- Layouts from earlier versions open fine. Keys without a tab go on **Main**, and any option that is missing gets its default (new options off).

---

## Command line (optional)

```
OSK_Makerv3.ahk /build layout.osk out.ahk
OSK_Makerv3.ahk /preset math|krita|coding out.ahk
```

---

## The exported keyboard

- Always on top, resizable, semi-transparent, and it never steals focus.
- Top bar: Snap to bottom, Snap to top, Collapse / Expand, Hide, Hover button, sticky Ctrl/Shift/Alt, Release held keys, Settings and About. Each one only appears if you turned it on.
- Below it: the tab bar, the pinned row, and the keys of the current tab.

## Related

`coding_osk.ahk` is the standalone single-file coding keyboard. See `README_Coding_Keyboard.md`. The **Coding keyboard** preset above has the same tabs and features, and you can export it as its own `.ahk` or `.exe`.
