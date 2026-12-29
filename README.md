# Colemak Toggle

A small Python script for Windows that switches your keyboard between QWERTY and Colemak with a hotkey. It remaps keys while it runs, so you don't need to install a keyboard layout.

I can't use it myself, but maybe you can.

## Setup

You need Windows and Python 3.

```
git clone https://github.com/Aiden-Jun/colemak-toggle.git
cd colemak-toggle
pip install numpy keyboard simpleaudio
```

If `simpleaudio` fails to build, install the [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and try again.

## Usage

```
python main.py
```

The script starts in QWERTY. Press `Ctrl+M` to switch layouts. A tone tells you which one you're in:

| Tone | Layout |
| --- | --- |
| Low (220 Hz) | Colemak |
| High (880 Hz) | QWERTY |

Press `Ctrl+C` in the terminal to quit.

## Layout

With Colemak on, the letter rows become:

```
Q W F P G J L U Y ;
A R S T D H N E I O
Z X C V B K M
```

Caps Lock is not remapped to Backspace, which some Colemak setups do.

## Changing things

Everything is in `main.py`:

- **Hotkey:** change `TOGGLE_KEY`, for example to `"ctrl+alt+c"`.
- **Layout:** edit `colemak_remap`. Each entry is `"QWERTY key": "new key"`.
- **Sounds:** change the frequency or `wave_type` (`sine`, `square`, `sawtooth`, `triangle`) in `noise1` and `noise2`.
