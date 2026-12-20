# OSK Maker v4

**English** and **Magyar** in one file: [English](#english) | [Magyar](#magyar)

---

## English

Design your own on-screen keyboard, then export it as a standalone `.ahk` script or a compiled `.exe`, so the keyboard fits you and not the other way around.

Made by Dani. Dani is *mozgássérült* (mobility-impaired) and builds accessibility tools where game and software companies don't.

Requires **AutoHotkey v2** on Windows. To make `.exe` files you also need the Ahk2Exe compiler (install AutoHotkey v2 with the compiler option).

---

### AI notice

This program was written with the help of an AI (Claude, by Anthropic). The code was checked by reading it and with automatic syntax checks, but it was not run on a real Windows machine by the AI, so it may contain bugs. Please test it before you rely on it. If something goes wrong, use the emergency killswitch hotkey (Ctrl+Alt+K by default) and report the error message.

---

### Quick start

1. Run `OSK_Makerv4.ahk`.
2. Pick a **Preset** (Blank, Math keyboard, Krita / drawing, Coding keyboard) and click **Load Preset**, or add your own keys.
3. Click **Preview** to try the keyboard.
4. Click **Generate .ahk...** or **Generate .exe...** to export it.

The keyboard you export never takes focus. It types into whatever window you were using before you clicked it.

---

### The editor

| Part | What it does |
|---|---|
| **Preset** | Starts from a ready-made layout. |
| **Open / Save layout** | Loads and saves a `.osk` layout file (see below). |
| **Key list** | Every key, with its tab, row, label, type and action. |
| **Tab / Switch value / Row / Label / Type / Action** | Fields for the key you are adding or editing. |
| **Add / Update / Delete / Up / Down** | Edit the list and change the order. |
| **Settings box** | Title, background colour, font size, transparency, width %, height, hover delay, the option checkboxes, the hotkey boxes and the Switch button name. |
| **Help** | Opens the manual in its own window: key types, tabs, the Switch button and every option. The help is no longer in the editor window itself. |
| **Preview, Generate .ahk, Generate .exe** | Try it, then export it. |
| **Language** | English or Magyar. The choice is remembered in `OSK_Maker.ini` next to the script. |
| **About** | Information about OSK Maker. |

#### Key types

- **Text** types the action text exactly as written. Good for symbols and words (`π`, `≤`, `return `).
- **Send** uses AutoHotkey `Send` syntax: `z`, `^c`, `{BackSpace}`, `{Esc}`. The sticky Ctrl, Shift and Alt buttons apply to Send keys.
- **Snippet** (new in v4) types the text and then puts the cursor where `<CURSOR>` is. For example, `if (<CURSOR>) {}` types `if () {}` with the cursor between the brackets. This is easier than the `{Left}` trick with Send.
- **Hold** is a press-and-hold toggle, such as `Space` or `Ctrl+Space`. Press once to hold, press again to release. Held keys are always released when the keyboard closes.

---

### Tabs (new in v4)

Every key has a **Tab**. The keyboard shows one tab at a time, with a tab bar above the keys.

- Keys with the same **Tab** and **Row** share a row. Rows are counted separately in each tab.
- Leave the Tab box empty and the key goes on the tab called **Main**. A layout with only one tab has no tab bar, so older layouts look exactly as before.
- The Tab box offers the tab names already in the layout. To make a new tab, type a new name.
- The tab named **`*`** is special: its keys are shown on **every** tab as a pinned row under the tab bar, so keys like Enter, Backspace and the arrows are always within reach.
- If there are too many tabs for the width, **◀ ▶** arrows scroll the tab bar.
- With hover mode on, hovering over a tab switches to it.

---

### The Switch button (new in v4)

Every key can have a **Switch value**. When the layout uses two or more values, the exported keyboard gets a **Switch button** on the top bar. Each click goes to the next value, and only the keys of the current value are shown. Keys with an empty Switch value are always shown.

You decide what the button changes: type its name in **Switch button name** in the Settings box. The Coding preset uses **Language**, and the Keywords and Snippets tabs change with it. You could just as well use **Layout** (for example QWERTY and Dvorak), **Mode**, **Hand** or **Game**. Add a Switch value to the keys that belong to each choice and leave the shared keys empty.

The button shows its name and the current value, for example `Language: Python`. The choice is remembered in the `.ini` file next to the keyboard, and with the Settings window option the user can also pick a value from a list there.

---

### Keyboard options (Settings box)

| Option | What it does in the exported keyboard |
|---|---|
| **Sticky Ctrl/Shift/Alt** | Adds Ctrl, Shift and Alt toggle buttons to the top bar. |
| **Hover button** | Adds a dwell-to-click mode: hold the mouse over a key to press it. |
| **Show the About button on the keyboard** | Adds an About button to the top bar. |
| **Switch button name** (new) | What the Switch button is called and what it changes (default `Language`). The button appears when the layout has two or more Switch values. |
| **Collapse / Expand button** | Shrinks the keyboard to its top bar, tab bar and pinned row, so you can see what you are typing. Click a tab, or the button again, to open it. The bottom edge stays where it was. |
| **Hotkeys + Hide button** | Turns on the global hotkeys, adds a **Hide** button, and shows a small **⌨ Open keyboard** button while the keyboard is hidden. |
| **Show/hide key, Collapse key, Killswitch** | The three hotkeys. Defaults: Ctrl+Alt+O, Ctrl+Alt+E and Ctrl+Alt+K. Click a box and press the keys you want. The killswitch can't be empty and no two hotkeys can match. |
| **HUD overlay** (new) | A small click-through overlay at the top of the screen showing the keyboard state (ON / MINI / HIDDEN), active modifiers and held keys, the last key pressed, and the killswitch hotkey. |
| **Settings window** (new) | Adds a **Settings** button to the exported keyboard. The person using the keyboard can then change the hotkeys, the transparency, the HUD, auto-collapse and the "Open keyboard" button, and open About, without the editor. The choices are saved in an `.ini` file next to the script or `.exe`, with the same name. |
| **Custom buttons tab** (new) | Adds a **Custom** tab where the person using the keyboard can add their own snippet buttons (**+ Add**, **− Remove**). Use `\n` for a new line and `<CURSOR>` for the cursor position. They are saved in the same `.ini` file. |
| **Auto-collapse after each key** (new) | The exported keyboard shrinks again after every key, so the code stays visible. Needs the Collapse button. The person using it can turn it on or off in the Settings window. |

When the exported keyboard closes by any route (the X, the killswitch, or a script error), it releases held keys and the Ctrl, Shift, Alt and Win keys.

---

### Presets

- **Math keyboard**: digits, operators, comparison signs, `√ π ∞ ∑ ∫ θ`, space and enter, plus a Greek row with **α β γ**.
- **Krita / drawing**: Krita shortcuts and pan, zoom and rotate hold keys, for one-handed drawing.
- **Coding keyboard**: the full coding keyboard with tabs. All the options above are on, except hover and About.
  - Pinned row on every tab: Tab, Enter, ⌫, Del, Esc, Space and the arrows.
  - **Letters**: letters and digits (the sticky Shift button makes capitals).
  - **Brackets**: single brackets and quotes, and pair buttons that put the cursor between them.
  - **Symbols**: operators such as `==`, `=>`, `&&`, `||`, `...`.
  - **Keywords** and **Snippets**: they follow the **Switch button**, which in this preset is called **Language**. Click it on the keyboard to go through General, Python, AutoHotkey, JavaScript, C/C++, C#, Java, Rust, Go, Lua, SQL and HTML/CSS. Each language has its own keywords (Text keys) and snippets with the cursor placed inside (Snippet keys), for example `def |():` in Python or `Hotkey("|", )` in AutoHotkey.
  - **Keys**: navigation and editing keys (word jumps, select line, copy, paste, undo, save, find, comment, F-keys).
  - **Custom**: your own buttons, added while using the keyboard.
  - It is a big layout. To keep only the languages you use, delete the other languages' keys in the editor (their Switch value is the language name), or load the preset and save your own `.osk`.

---

### Layout files (`.osk`)

A layout is a plain text file with tab-separated lines:

```
OSKLAYOUT<TAB>1
SET<TAB>title<TAB>Coding On-Screen Keyboard
SET<TAB>widthPct<TAB>70
KEY<TAB>1<TAB>Send<TAB>q<TAB>q<TAB>Letters
KEY<TAB>1<TAB>Snippet<TAB>()<TAB>(<CURSOR>)<TAB>Brackets
KEY<TAB>1<TAB>Text<TAB>def<TAB>def <TAB>Keywords<TAB>Python
```

- `SET` lines hold the settings: `title`, `bg`, `fontSize`, `trans`, `widthPct`, `height`, `hoverDelay`, `sticky`, `hoverBtn`, `aboutBtn`, `collapseBtn`, `hotkeys`, `hkToggle`, `hkCollapse`, `hkKill`, `switchName`, `hud`, `settingsWin`, `customTab`, `autoCollapse`.
- `KEY` lines are: row, type (`Text`, `Send`, `Snippet` or `Hold`), label, action, tab and Switch value. The tab (sixth field) and the Switch value (seventh) are optional.
- Layouts from earlier versions open fine. Keys without a tab go on **Main**, and any option that is missing gets its default (new options off).

---

### Command line (optional)

```
OSK_Makerv4.ahk /build layout.osk out.ahk
OSK_Makerv4.ahk /preset math|krita|coding out.ahk
```

---

### The exported keyboard

- Always on top, resizable, semi-transparent, and it never steals focus.
- Top bar: Snap to bottom, Snap to top, Collapse / Expand, Hide, the Switch button, Hover button, sticky Ctrl/Shift/Alt, Release held keys, Settings and About. Each one only appears if you turned it on.
- Below it: the tab bar, the pinned row, and the keys of the current tab.

### What's new

**Version 4**
- Tabs, with a pinned row (the tab named `*`) and a scrolling tab bar.
- The **Snippet** key type, which puts the cursor where `<CURSOR>` is.
- New options for the exported keyboard: HUD overlay, Settings window, Custom buttons tab, auto-collapse after each key.
- The **Switch button**: keys can belong to a value of a switch, and you name what it changes. The **Coding keyboard** preset is now a full tabbed keyboard whose Keywords and Snippets tabs change with the programming language (Python, AutoHotkey, JavaScript, C/C++, C#, Java, Rust, Go, Lua, SQL, HTML/CSS and General).
- A **Help** button with the manual in its own window, instead of help text in the editor, and an editor that fits smaller screens.
- An AI notice in the About windows, and this README in Hungarian too.

**Version 3**
- The Coding keyboard preset, the Collapse / Expand button, the hotkeys with the Hide button, the emergency killswitch, the About-button toggle, and α β γ in the Math preset.

### Related

`coding_osk.ahk` is the standalone single-file coding keyboard. See `README_Coding_Keyboard.md`. The **Coding keyboard** preset above has the same bar and features, with a Language switch for the Keywords and Snippets tabs, and you can export it as its own `.ahk` or `.exe`.

---

## Magyar

Tervezd meg a saját képernyő-billentyűzetedet, majd exportáld önálló `.ahk` szkriptként vagy lefordított `.exe` fájlként, hogy a billentyűzet alkalmazkodjon hozzád, és ne fordítva.

Készítette: Dani. Dani *mozgássérült*, és akadálymentesítő eszközöket készít ott, ahol a játék- és szoftvergyártók nem teszik.

Windows és **AutoHotkey v2** szükséges. `.exe` fájlokhoz az Ahk2Exe fordító is kell (telepítsd az AutoHotkey v2-t a fordító opcióval).

---

### MI-figyelmeztetés

Ezt a programot mesterséges intelligencia (Claude, Anthropic) segítségével írták. A kódot átolvasással és automatikus szintaxis-ellenőrzéssel ellenőrizték, de az MI nem futtatta valódi Windows gépen, ezért hibákat tartalmazhat. Használat előtt próbáld ki. Ha valami rosszul működik, használd a vészleállító gyorsbillentyűt (alapból Ctrl+Alt+K), és küldd el a hibaüzenetet.

---

### Gyors kezdés

1. Indítsd el az `OSK_Makerv4.ahk` fájlt.
2. Válassz egy **Sablont** (Üres, Matematika billentyűzet, Krita / rajzolás, Programozói billentyűzet), és kattints a **Sablon betöltése** gombra, vagy adj hozzá saját billentyűket.
3. Kattints az **Előnézet** gombra a billentyűzet kipróbálásához.
4. Kattints a **.ahk létrehozása...** vagy **.exe létrehozása...** gombra az exportáláshoz.

Az exportált billentyűzet soha nem veszi át a fókuszt: abba az ablakba ír, amelyet a kattintás előtt használtál.

---

### A szerkesztő

| Rész | Mit csinál |
|---|---|
| **Sablon** | Kész elrendezésből indul. |
| **Elrendezés megnyitása / mentése** | `.osk` elrendezésfájlt tölt be és ment (lásd lent). |
| **Billentyűlista** | Minden billentyű a fülével, sorával, feliratával, típusával és műveletével. |
| **Fül / Kapcsoló érték / Sor / Felirat / Típus / Művelet** | A hozzáadott vagy szerkesztett billentyű mezői. |
| **Hozzáadás / Frissítés / Törlés / Fel / Le** | A lista szerkesztése és a sorrend módosítása. |
| **Beállítások doboz** | Cím, háttérszín, betűméret, átlátszóság, szélesség %, magasság, rámutatási késleltetés, a beállítás-jelölőnégyzetek, a gyorsbillentyű-mezők és a Kapcsoló gomb neve. |
| **Súgó** | Megnyitja a kézikönyvet egy külön ablakban: billentyűtípusok, fülek, a Kapcsoló gomb és minden beállítás. A súgó már nem a szerkesztő ablakában van. |
| **Előnézet, .ahk létrehozása, .exe létrehozása** | Kipróbálás, majd exportálás. |
| **Nyelv** | English vagy Magyar. A választás az `OSK_Maker.ini` fájlban marad meg a szkript mellett. |
| **Névjegy** | Információ az OSK Makerről. |

#### Billentyűtípusok

- **Text** pontosan úgy írja be a művelet szövegét, ahogy megadtad. Jó szimbólumokhoz és szavakhoz (`π`, `≤`, `return `).
- **Send** AutoHotkey `Send` szintaxist használ: `z`, `^c`, `{BackSpace}`, `{Esc}`. A ragadó Ctrl, Shift és Alt gombok a Send billentyűkre vonatkoznak.
- **Snippet** (újdonság a v4-ben) beírja a szöveget, majd a kurzort a `<CURSOR>` helyére teszi. Például az `if (<CURSOR>) {}` beírja: `if () {}`, a kurzor a zárójelek között marad. Ez egyszerűbb, mint a `{Left}` trükk a Sendnél.
- **Hold** nyomva tartó kapcsoló, például `Space` vagy `Ctrl+Space`. Egyszer megnyomva lenyomva tartja, újra megnyomva felengedi. A billentyűzet bezárásakor a nyomva tartott billentyűk mindig felengedésre kerülnek.

---

### Fülek (újdonság a v4-ben)

Minden billentyűnek van egy **Füle**. A billentyűzet egyszerre egy fület mutat, a billentyűk fölött fülsávval.

- Az azonos **Fül** és **Sor** értékű billentyűk egy sorba kerülnek. A sorokat minden fülön külön számoljuk.
- Ha a Fül mezőt üresen hagyod, a billentyű a **Main** nevű fülre kerül. Az egyetlen fülből álló elrendezésnek nincs fülsávja, így a régi elrendezések pontosan úgy néznek ki, mint korábban.
- A Fül mező felkínálja az elrendezésben már meglévő fülneveket. Új fülhöz írj be új nevet.
- A **`*`** nevű fül különleges: a billentyűi **minden** fülön megjelennek rögzített sorként a fülsáv alatt, így az olyan billentyűk, mint az Enter, a Backspace és a nyilak, mindig kéznél vannak.
- Ha a szélességhez túl sok a fül, a **◀ ▶** nyilak görgetik a fülsávot.
- Bekapcsolt rámutatás módban a fül fölé húzva az egeret átvált arra a fülre.

---

### A Kapcsoló gomb (újdonság a v4-ben)

Minden billentyűnek lehet **Kapcsoló értéke**. Ha az elrendezés két vagy több értéket használ, az exportált billentyűzet kap egy **Kapcsoló gombot** a felső sávon. Minden kattintás a következő értékre lép, és csak az aktuális érték billentyűi látszanak. Az üres Kapcsoló értékű billentyűk mindig látszanak.

Te döntöd el, mit vált a gomb: írd be a nevét a Beállítások doboz **Kapcsoló gomb neve** mezőjébe. A Programozói sablon a **Language** nevet használja, és a Keywords és Snippets fül ezzel változik. Használhatod a **Layout** (például QWERTY és Dvorak), **Mode**, **Hand** vagy **Game** nevet is. Add meg a Kapcsoló értéket azoknak a billentyűknek, amelyek egy-egy választáshoz tartoznak, a közös billentyűknél pedig hagyd üresen.

A gomb a nevét és az aktuális értéket mutatja, például `Language: Python`. A választás a billentyűzet melletti `.ini` fájlban marad meg, a Beállítások ablak opcióval pedig a használó listából is választhat.

---

### Billentyűzet-beállítások (Beállítások doboz)

| Beállítás | Mit csinál az exportált billentyűzetben |
|---|---|
| **Ragadó Ctrl/Shift/Alt** | Ctrl, Shift és Alt kapcsológombokat ad a felső sávhoz. |
| **Rámutatás gomb** | Rámutatásos kattintás módot ad: tartsd az egeret egy billentyű fölött a megnyomásához. |
| **Névjegy gomb megjelenítése a billentyűzeten** | Névjegy gombot ad a felső sávhoz. |
| **Kapcsoló gomb neve** (új) | Hogy hívják a Kapcsoló gombot, és mit vált (alapértelmezés: `Language`). A gomb akkor jelenik meg, ha az elrendezésben két vagy több Kapcsoló érték van. |
| **Összecsukás / kinyitás gomb** | A billentyűzetet a felső sávra, a fülsávra és a rögzített sorra zsugorítja, hogy lásd, amit írsz. Kattints egy fülre vagy újra a gombra a kinyitáshoz. Az alsó szél a helyén marad. |
| **Gyorsbillentyűk + Elrejtés gomb** | Bekapcsolja a globális gyorsbillentyűket, ad egy **Elrejtés** gombot, és a rejtett billentyűzet mellett egy kis **⌨ Billentyűzet megnyitása** gombot mutat. |
| **Mutat/rejt gomb, Összecsukás, Vészleállítás** | A három gyorsbillentyű. Alapértelmezés: Ctrl+Alt+O, Ctrl+Alt+E és Ctrl+Alt+K. Kattints egy mezőre, és nyomd le a kívánt billentyűket. A vészleállítás nem lehet üres, és két gyorsbillentyű nem egyezhet. |
| **HUD kijelző** (új) | Kis, átkattintható kijelző a képernyő tetején: a billentyűzet állapota (BE / MINI / REJTVE), az aktív módosítók és nyomva tartott billentyűk, az utolsó billentyű és a vészleállító gyorsbillentyű. |
| **Beállítások ablak** (új) | **Beállítások** gombot ad az exportált billentyűzethez. A használó a szerkesztő nélkül módosíthatja a gyorsbillentyűket, az átlátszóságot, a HUD-ot, az automatikus összecsukást és a „Billentyűzet megnyitása” gombot, és megnyithatja a Névjegyet. A választások a szkript vagy `.exe` mellett, azonos nevű `.ini` fájlban tárolódnak. |
| **Egyéni gombok fül** (új) | **Egyéni** fület ad, ahol a használó saját snippet gombokat vehet fel (**+ Hozzáadás**, **− Törlés**). Új sorhoz `\n`, a kurzor helyéhez `<CURSOR>` használható. Ugyanabba az `.ini` fájlba mentődnek. |
| **Automatikus összecsukás minden billentyű után** (új) | Az exportált billentyűzet minden billentyű után újra összezsugorodik, így a kód látható marad. Az összecsukás gomb kell hozzá. A használó a Beállítások ablakban ki- és bekapcsolhatja. |

Amikor az exportált billentyűzet bármilyen módon bezárul (X, vészleállítás vagy szkripthiba), felengedi a nyomva tartott billentyűket, valamint a Ctrl, Shift, Alt és Win billentyűket.

---

### Sablonok

- **Matematika billentyűzet**: számjegyek, műveleti jelek, összehasonlító jelek, `√ π ∞ ∑ ∫ θ`, szóköz és enter, valamint egy görög sor **α β γ** betűkkel.
- **Krita / rajzolás**: Krita gyorsbillentyűk és mozgatás, nagyítás, forgatás nyomva tartó billentyűk, egykezes rajzoláshoz.
- **Programozói billentyűzet**: a teljes programozói billentyűzet fülekkel. A fenti beállítások mind be vannak kapcsolva, a rámutatás és a Névjegy kivételével.
  - Rögzített sor minden fülön: Tab, Enter, ⌫, Del, Esc, Space és a nyilak.
  - **Letters**: betűk és számjegyek (a ragadó Shift gomb nagybetűt ad).
  - **Brackets**: zárójelek és idézőjelek, valamint párgombok, amelyek a kurzort a két jel közé teszik.
  - **Symbols**: műveleti jelek, például `==`, `=>`, `&&`, `||`, `...`.
  - **Keywords** és **Snippets**: a **Kapcsoló gombot** követik, amelyet ebben a sablonban **Language** néven hívunk. A billentyűzeten rákattintva végigmehetsz a General, Python, AutoHotkey, JavaScript, C/C++, C#, Java, Rust, Go, Lua, SQL és HTML/CSS értékeken. Minden nyelvnek saját kulcsszavai (Text billentyűk) és a kurzort a megfelelő helyre tevő snippetjei (Snippet billentyűk) vannak, például `def |():` Pythonban vagy `Hotkey("|", )` AutoHotkeyban.
  - **Keys**: navigációs és szerkesztő billentyűk (szóugrás, sor kijelölése, másolás, beillesztés, visszavonás, mentés, keresés, megjegyzés, F-billentyűk).
  - **Egyéni**: saját gombok, amelyeket a billentyűzet használata közben veszel fel.
  - Ez nagy elrendezés. Ha csak a használt nyelveket szeretnéd megtartani, töröld a többi nyelv billentyűit a szerkesztőben (a Kapcsoló értékük a nyelv neve), vagy töltsd be a sablont, és mentsd el saját `.osk` fájlként.

---

### Elrendezésfájlok (`.osk`)

Az elrendezés egyszerű, tabulátorral tagolt szövegfájl:

```
OSKLAYOUT<TAB>1
SET<TAB>title<TAB>Coding On-Screen Keyboard
SET<TAB>widthPct<TAB>70
KEY<TAB>1<TAB>Send<TAB>q<TAB>q<TAB>Letters
KEY<TAB>1<TAB>Snippet<TAB>()<TAB>(<CURSOR>)<TAB>Brackets
KEY<TAB>1<TAB>Text<TAB>def<TAB>def <TAB>Keywords<TAB>Python
```

- A `SET` sorok a beállításokat tartalmazzák: `title`, `bg`, `fontSize`, `trans`, `widthPct`, `height`, `hoverDelay`, `sticky`, `hoverBtn`, `aboutBtn`, `collapseBtn`, `hotkeys`, `hkToggle`, `hkCollapse`, `hkKill`, `switchName`, `hud`, `settingsWin`, `customTab`, `autoCollapse`.
- A `KEY` sorok: sor, típus (`Text`, `Send`, `Snippet` vagy `Hold`), felirat, művelet, fül és Kapcsoló érték. A fül (hatodik mező) és a Kapcsoló érték (hetedik) elhagyható.
- A korábbi verziók elrendezései gond nélkül megnyílnak. A fül nélküli billentyűk a **Main** fülre kerülnek, a hiányzó beállítások pedig alapértéket kapnak (az újak kikapcsolva).

---

### Parancssor (nem kötelező)

```
OSK_Makerv4.ahk /build layout.osk out.ahk
OSK_Makerv4.ahk /preset math|krita|coding out.ahk
```

---

### Az exportált billentyűzet

- Mindig felül van, átméretezhető, félig átlátszó, és soha nem veszi át a fókuszt.
- Felső sáv: Igazítás alulra, Igazítás felülre, Összecsukás / kinyitás, Elrejtés, a Kapcsoló gomb, Rámutatás gomb, ragadó Ctrl/Shift/Alt, Nyomva tartottak felengedése, Beállítások és Névjegy. Mindegyik csak akkor jelenik meg, ha bekapcsoltad.
- Alatta: a fülsáv, a rögzített sor és az aktuális fül billentyűi.

### Újdonságok

**4-es verzió**
- Fülek, rögzített sorral (a `*` nevű fül) és görgethető fülsávval.
- A **Snippet** billentyűtípus, amely a kurzort a `<CURSOR>` helyére teszi.
- Új beállítások az exportált billentyűzethez: HUD kijelző, Beállítások ablak, Egyéni gombok fül, automatikus összecsukás minden billentyű után.
- A **Kapcsoló gomb**: a billentyűk egy kapcsoló értékéhez tartozhatnak, és te nevezed el, mit vált. A **Programozói billentyűzet** sablon most már teljes, fülekre osztott billentyűzet, amelynek Keywords és Snippets füle a programozási nyelvvel változik (Python, AutoHotkey, JavaScript, C/C++, C#, Java, Rust, Go, Lua, SQL, HTML/CSS és General).
- **Súgó** gomb, a kézikönyvvel egy külön ablakban a szerkesztőben lévő súgószöveg helyett, és a szerkesztő kisebb képernyőre is elfér.
- MI-figyelmeztetés a Névjegy ablakokban, és ez a README magyarul is.

**3-as verzió**
- A Programozói billentyűzet sablon, az Összecsukás / kinyitás gomb, a gyorsbillentyűk az Elrejtés gombbal, a vészleállítás, a Névjegy gomb ki- és bekapcsolása, valamint az α β γ a Matematika sablonban.

### Kapcsolódó

A `coding_osk.ahk` az önálló, egyfájlos programozói billentyűzet. Lásd: `README_Coding_Keyboard.md`. A fenti **Programozói billentyűzet** sablon ugyanazt a sávot és funkciókat tartalmazza, a Keywords és Snippets fület váltó Nyelv kapcsolóval, és exportálható önálló `.ahk` vagy `.exe` fájlként.
