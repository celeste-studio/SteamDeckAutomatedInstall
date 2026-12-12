# SteamDeckAutomatedInstall

An automated setup script for installing Windows on the Steam Deck, with
drivers, audio (EqualizerAPO), and controller support configured in one run.

> **⚠️ Hardware scope:** This script was built and tested on the **launch
> Steam Deck (LCD, 2022)**. It is **not tested on any other Steam Deck
> hardware revisions** (e.g. the OLED model), and the driver and
> configuration assumptions may not hold across generations. This project
> is kept available as-is for launch Deck users and as a reference for
> automated Windows-on-Steam-Deck setups. Issues and PRs are welcome, but
> response times may be slow.

## Instructions for Install
- Download ZIP package
- Extract to a directory
- Right-click StartScript.bat
- Click on "Run As Administrator"
- On APU setup, install as normal, but do not click "Reboot" at the end
   - Click "Finish" instead
- EquilizerAPO will create a popup asking which audio device to apply to.
   - Select "Speakers"
   - Move to the next tab (Capture Devices) and select "Microphone"
- SteamDeckTools configuration will prompt for consent to submitting anonymous error and version data
   - Yes will allow this data to be submit
   - No will disable the submission of data, but will also disable auto updating
- Allow script to run to completion
- Reboot system once script is complete
