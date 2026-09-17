# AlphaCore Bench & the RECODE Trilogy

**AlphaCore Bench** (currently **v1.1.0**, shown next to the title on the page) is a browser-based
simulator for the AlphaCore hexagonal teaching board that appears throughout the RECODE trilogy — drag
modules onto its edges, build composite modules in the editor, write `setup()`/`loop()` code, and watch it
run.

▶️ **[Try AlphaCore Bench](https://jasonyangwd.github.io/alphacore-bench/)** — runs entirely in your browser, nothing to install.

## Read the story

RECODE is a 3-book trilogy, free to read on Wattpad:

| Book | Link |
|------|------|
| **REBOOT** (Book 1) | https://www.wattpad.com/myworks/357697762-recode-reboot |
| **REVOLT** (Book 2) | https://www.wattpad.com/myworks/414825912-recode-2-revolt |
| **RELOAD** (Book 3) | https://www.wattpad.com/myworks/414826281-recode-3-reload |

**How to read:** open any of the links above, tap into the first chapter, and read free in the Wattpad app
or browser. No account needed to read — creating a free Wattpad account lets you vote, comment, and get
notified of new chapters.

## Follow along

📬 **Substack:** https://recodestory.substack.com/ — behind-the-scenes notes, release updates, and extra
content tied to the story. Enter your email on the page and click **Subscribe** to get new posts by email;
no payment required.

## How to use AlphaCore Bench

1. Open https://jasonyangwd.github.io/alphacore-bench/ in any modern browser (desktop or mobile).
2. Drag a part from the **Toolbox** onto one of the board's 6 edges. Each edge is a 7-pin connector,
   matching the real AlphaCore board: 4 GPIO pins — 3 ADC-capable (DO/DI/PWM/ADC), 1 digital-only
   (DO/DI/PWM, no ADC) — plus a shared I2C bus. Parts can share an edge as long as their combined GPIO
   cost fits in that edge's 4 pins *and* their combined ADC need fits in its 3 ADC-capable pins — I2C
   parts are free and don't count against either budget. Each edge shows a live "x/4 pins" readout (with
   an ADC count alongside it once any ADC part is attached), plus an I2C count if any I2C parts are
   attached.
3. Want to combine several parts into one module? Click **+ Build module** to open the editor (it opens as
   a popup — close it with its **×**, a click outside it, or Escape). The draft area looks like the board
   itself — a grid of part chips, each with its own name field. Naming a part isn't just cosmetic: it
   prefixes that part's calls in the finished module's API. Two `AlphaMotor` parts named "Front" and "Back"
   give you `.FrontSetSpeed()`/`.FrontStop()` and `.BackSetSpeed()`/`.BackStop()`; an unnamed part keeps its
   plain call name and only gets a numeric suffix if it collides with another unnamed part's call. Name the
   module itself, then save it to the toolbox as a single draggable spec — a compound module fills the
   *whole* edge placeholder when dropped (all 4 pin cells, with its sub-icons in a 2×2 grid), where a single
   part still takes just one corner.
4. A saved custom module's toolbox card has three icons: **✎** reopens the editor pre-loaded with that
   module's parts and names so you can change them (Save then updates it in place — already-attached copies
   on the board keep the parts they were built with; only future drags pick up the edit), **⇩** downloads
   that one module as its own `.json` file, and **×** removes it from the toolbox. A separate **Import
   module…** button reads one of those `.json` files back in as a new toolbox entry — useful for moving or
   sharing a single module across browsers/devices, since the toolbox otherwise only persists per-browser.
5. Click the **×** in an edge's corner to detach everything attached to that edge. This also removes every
   line in the code editor that references those parts' bindings (their `Init()` calls and any other calls
   on them), not just the setup lines.
6. Edit the `setup()`/`loop()` code in the **Notebook** panel, then hit **Run** to simulate it live. A
   part's (or compound module's) binding name in the code is shown on it and can be renamed by clicking it
   — every use of the old name in the code updates to match. A name that's invalid or already taken by
   another part on the board is rejected (the field flashes red) rather than silently failing.
7. The right-hand sidebar in the Notebook lists every attached part's calls in one column. Drag an entry
   into the code editor to drop it at that exact spot, or click one to insert it at your last cursor
   position — handy once you've got several parts attached and don't want to type full call signatures by
   hand.
8. **Save circuit** downloads the current board layout (which parts are on which edge, with their names)
   plus your `setup()`/`loop()` code as a `.json` file. **Load circuit** reads one of those files back in,
   rebuilding the board and replacing the code editor's contents — use this to keep a project between
   sessions, back it up, or hand it to someone else to open on their own machine.
9. Everything runs locally in your browser — no install, no account, no data leaves your machine (custom
   modules you build are saved to your browser's local storage so they're still there next time you visit
   on the same device/browser; saved circuit and module files are separate and live wherever you download
   them).

## Parts in the toolbox

| Part | What it is | Pin cost |
|------|-----------|----------|
| AlphaLED | LED | 1 GPIO (DO) |
| AlphaButton | Momentary button | 1 GPIO (DI) |
| AlphaBuzzer | Piezo buzzer | 1 GPIO (DO) |
| AlphaDial | Potentiometer | 1 GPIO (ADC) |
| AlphaServo | Servo motor | 1 GPIO (PWM) |
| AlphaLight | Photodiode / LDR light sensor | 1 GPIO (ADC) |
| AlphaMotor | DC motor with speed feedback | 2 GPIO (PWM + ADC) |
| AlphaJoystick | 2-axis joystick | 2 GPIO (ADC ×2) |
| AlphaMotion | PIR-style motion sensor — click it to simulate someone passing by | 1 GPIO (DI) |
| AlphaRelay | Relay (click-flash when toggled) | 1 GPIO (DO) |
| AlphaDisplay | LCD/OLED text display | I2C bus (no GPIO pins) |

Parts marked **ADC** need one of an edge's 3 ADC-capable pins — an edge can hold at most 3 such parts
(e.g. 3× AlphaLight, or 1× AlphaJoystick + 1× AlphaDial) even if a 4th GPIO slot is still free, since that
last pin is digital-only.
