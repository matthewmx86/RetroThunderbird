# RetroThunderbird
Outlook inspired userChrome themes for Thunderbird.

## Screenshots
![OutlookXP](Screenshots/OutlookXP.png)

# Installation

### 1. Enable userChrome.css

1. Open Thunderbird.
2. Go to **Settings → General** and scroll down to the bottom.
3. Click **Config Editor…**
4. Search for `toolkit.legacyUserProfileCustomizations.stylesheets`
5. Set it to `true` (double-click to toggle).

### 2. Locate your profile folder

- **Windows**: `%APPDATA%\Thunderbird\Profiles\`
- **macOS**: `~/Library/Thunderbird/Profiles/`
- **Linux**: `~/.thunderbird/`

Inside that folder you’ll see one or more profile directories (they usually end in `.default` or `.default-release`). Open the one you’re currently using.

### 3. Install the theme files

1. Inside your profile folder, create a new folder named `chrome` (all lowercase) if it doesn’t already exist.
2. Copy the following into the `chrome` folder:
   - `userChrome.css`
   - the `images` folder
3. Restart Thunderbird.

Your profile should now look something like this:

```
Profile-folder/
└── chrome/
    ├── userChrome.css
    └── images/
        └── (theme icons)
```
The theme should load automatically after restarting thunderbird

# Third-party icons
Some toolbar icons are from “Windows XP scalable icontheme” by Blackcrack (blackysgate.de),
licensed under Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA).
Original: https://store.kde.org/p/1925937

These icons remain under CC BY-SA. The rest of this project is licensed under [MIT / Apache 2.0].
