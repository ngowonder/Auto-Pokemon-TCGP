# Auto Pokemon TCG Pocket

<a href="https://www.buymeacoffee.com/ngowonder" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>  <a href='https://ko-fi.com/F1F21AN8FX' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

Auto Pokemon TCG Pocket automates daily tasks in Pokemon TCG Pocket using BlueStacks and computer vision (OpenCV template matching + PyAutoGUI).

## What it does

- **Booster packs:** opens your free daily pack(s) — configure which packs in `config.yaml`; if several are listed, one is picked at random per run
- **Gifts:** claims your daily gifts
- **Shop:** claims shop daily gifts
- **Wonder picks:** auto-picks Chansey, Rare, and Bonus picks (special picks use stamina; skipped when stamina is low)
- **Missions:** claims completed mission rewards
- **Battle:** runs solo event battles — difficulty, defeat-retry, and victory-repeat are configurable

## Requirements

- Windows
- [BlueStacks](https://www.bluestacks.com) (free Android emulator)
- Python version 3.09+

## Crucial Settings

Templates are sized for 1600x900 resolution. The resolution and screen size must match.
Templates are in English.

### Bluestacks Display settings

- display resolution: 1600x900
- dpi: 320
- interface scaling: 100% Default
<img width="839" height="405" alt="bluestacks_setting_display" src="https://github.com/user-attachments/assets/00e97775-b352-4ca2-9580-fb40a8abf703" />

### Enable "Fix Window Size"

- Menu Button (next to the Minimize button, top of player), so the BlueStack Player doesn't accidentally change size
<img width="538" height="168" alt="bluestacks_setting_window_size" src="https://github.com/user-attachments/assets/b41d10d5-3a05-4ab5-aec1-f112033a2b8c" />

If your emulator changed window sizes, use this [solution](https://github.com/ngowonder/Auto-Pokemon-TCGP/issues/8#issuecomment-3180825665)

## Getting started

1. Install python requirements:
    - `pip install -r requirements.txt` (or `py -m pip install -r requirements.txt`)
2. Copy `example.config.yaml` to `config.yaml`
3. Edit `config.yaml` — set `desired_booster_packs` (see below)
4. Open BlueStacks and get to the game's Start Game or Home screen
5. Run the script:
    - `py auto_pokemon_tcgp.py` (or `py -m auto_pokemon_tcgp`)

## Config (config.yaml)

### desired_booster_packs

Open `config.yaml` in a text editor and comment/uncomment entries with `#`:
- Preset lists are included for **All Packs**, **A Series**, **B Series**, and **C Series** — uncomment the one you want (or build your own list, block style, one pack per line)
- If multiple packs are listed, one is randomly selected per run
- Pack names must match exactly — an unknown name stops the script with an error
- For the complete, up-to-date list, see `example.config.yaml` (updated with each release)
