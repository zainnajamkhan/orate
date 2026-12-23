<img src=".github/assets/header.png" width="100%" alt="Orate: hold a key, talk, and the words appear at your cursor">

# Orate

[![Tests](https://github.com/zainnajamkhan/orate/actions/workflows/tests.yml/badge.svg)](https://github.com/zainnajamkhan/orate/actions/workflows/tests.yml)

Hold a key, talk, and the words appear wherever your cursor already is.

It runs on your Mac: no account and no server. There's no model to pick or set up either,
because macOS 26 supplies and maintains the speech model.

**Status:** the full loop works, from holding the shortcut to typed text. Not released yet.

## How fast it is

Time from the end of speech to the finished text, measured on macOS 26.6.2:

| Speech | Wait |
|---|---|
| 1.8 s, one sentence | 0.126 s |
| 8.8 s, two sentences | 0.155 s |
| 22.0 s, a paragraph | 0.094 s |

The audio is fed in at the pace it was spoken, as a live microphone would, and the clock
starts when it ends. The speech is synthetic, from `say`. The first words take about a
second to appear, whatever the length. Measure it yourself:

```bash
say -o /tmp/short.aiff "can we push the meeting to Thursday"
swift run orate-spike-latency /tmp/short.aiff
```

## Choices worth knowing

- **The shortcut needs no Accessibility permission.** It uses Carbon's `RegisterEventHotKey`.
- **The microphone opens on press and closes on release,** so the recording indicator is honest.
- **It types instead of pasting,** so your clipboard survives. That part needs Accessibility.
  Without it, Orate copies the text and says so.
- **One copy runs at a time.** Two would both claim the shortcut and the microphone.

<img src="docs/assets/hero-welcome.png" width="49%" alt="The welcome screen"> <img src="docs/assets/screen-shortcut.png" width="49%" alt="Choosing a shortcut">

## Run it

Needs macOS 26 and Xcode 26.

```bash
open Orate.xcodeproj                 # the real app, menu bar and all
swift run orate-onboarding-preview   # just the first run flow
swift run orate-shots ~/Desktop/shots   # every screen, light and dark, as PNGs
swift test                           # 26 tests
```

The default shortcut is Control, Option and Space. The log is at
`~/Library/Logs/Orate/orate.log`, also reachable from the menu bar.

## Not there yet

- No Settings window. First run offers three fixed shortcuts.
- Escape cancels only while an Orate window is in front.
- No history or per-app preferences.

It will ship outside the Mac App Store, because typing into another app needs the
Accessibility API and the sandbox forbids that.
