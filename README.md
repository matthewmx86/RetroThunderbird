# RetroThunderbird
Outlook inspired userChrome themes for Thunderbird.



## Third-party icons
Some toolbar icons are from “Windows XP scalable icontheme” by Blackcrack (blackysgate.de),
licensed under Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA).
Original: https://store.kde.org/p/1925937

These icons remain under CC BY-SA. The rest of this project is licensed under [MIT / Apache 2.0].

## Installation
1. Enable userChrome.css

    Open Thunderbird.
    Go to Settings → General and scroll down to the bottom.
    Click Config Editor…
    Search for toolkit.legacyUserProfileCustomizations.stylesheets
    Set it to true (double-click to toggle).

2. Locate your profile folder
    Windows: %APPDATA%\Thunderbird\Profiles\
    macOS: ~/Library/Thunderbird/Profiles/
    Linux: ~/.thunderbird/

Inside that folder you’ll see one or more profile directories (they usually end in .default or .default-release). Open the one you’re currently using.
3. Install the theme files

    Inside your profile folder, create a new folder named chrome (all lowercase) if it doesn’t already exist.
    Copy the following into the chrome folder:
        userChrome.css
         images folder
         
    Restart Thunderbird.

Your profile should now look something like this:
Profile-folder/
└── chrome/
    ├── userChrome.css
    └── images/
        └── (theme icons)
