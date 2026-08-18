# Android TV

Fulguris works with Android TV remotes and game controllers. Most of the browser UI —
the toolbar, tab switcher, menus and settings — is navigated with the D‑pad (the
directional arrows) and the select button, just like any other TV app.

Web pages, however, often expect a mouse: they have hover menus, small links and
buttons that are hard to reach with plain up/down/left/right focus jumps. **Cursor mode**
solves this by putting a movable on‑screen pointer over the web page.

> If your remote already has a real pointer or touchpad (for example the Fire TV remote),
> the system draws its own pointer and you don't need cursor mode — it's meant for plain
> D‑pad remotes and game controllers that don't carry pointer coordinates.

## What cursor mode does

- Shows an arrow cursor on top of the web page.
- **D‑pad** arrows move the cursor; a game controller's **left stick** moves it too.
- The **select / OK** button (or a controller's **A** button) clicks whatever is under
  the cursor. Pages get a real mouse‑style interaction, so hover effects and precise
  links/buttons work.
- Pushing against the edge of the page **scrolls** it, so you can reach content further
  down without losing the cursor off‑screen.

While cursor mode is on, the D‑pad drives the cursor instead of jumping between on‑screen
controls. Turn it off to go back to normal focus navigation of the toolbar, tabs and menus.

## Turning cursor mode on and off

There are two ways to toggle it:

1. **Hotkey** — press and **hold** the **fast‑forward** button (⏩) on your remote for about
   half a second. A short *"Cursor mode on / off"* message confirms the change. This
   shortcut can be disabled in settings (see below).
2. **Menu** — open the main menu and toggle the **Cursor** item (it shows a check mark when
   cursor mode is on). The **Cursor** menu item only appears on Android TV or when a
   gamepad / joystick / D‑pad remote is connected, and it appears automatically as soon as
   you plug such a device in.

When you turn cursor mode **off**, focus returns to the menu button in the toolbar so you
have a predictable starting point for D‑pad navigation.

## Settings

Under **Settings → General → Cursor**:

- **Cursor mode hotkey** — enable or disable the hold‑fast‑forward shortcut (on by default).
  The **Cursor** menu item still works regardless of this setting.
- **Cursor speed** — how fast the cursor moves; holding a direction accelerates it.
