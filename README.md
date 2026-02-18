# 木鱼 (Muyu) - Wooden Fish Clicker

A simple wooden fish clicking game built with [Defold](https://defold.com/).

Tap the wooden fish to accumulate merit (功德).

## Features

- Click/tap the wooden fish to gain merit (+1 per tap)
- Watch a rewarded ad for +100 merit bonus
- Auto-save progress (compatible with incognito mode)
- Widescreen 960×540 layout
- Poki SDK integrated (gameplay events, commercial breaks, rewarded breaks)
- Keyboard support: ESC to pause, Space to tap

## Project Structure

```
game.project          — Project configuration
main/
  main.collection     — Main scene
  muyu.gui            — GUI layout (muyu, merit counter, buttons, overlays)
  muyu.gui_script     — Game logic (state machine, Poki SDK, save/load)
  muyu.script         — Sound playback and audio mute control
assets/
  images/muyu.jpg     — Wooden fish image
  sounds/mokugyo.wav  — Knock sound effect
  font/               — Font resources
  sprites.atlas       — Texture atlas
input/
  game.input_binding  — Input bindings (touch, pause, space)
```

## Build

Open the project in Defold Editor, then:
- **Test**: Project → Build (Ctrl+B)
- **Bundle for Poki**: Project → Bundle → HTML5

## License

CC0 1.0 Universal
