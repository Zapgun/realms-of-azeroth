# Realms of Azeroth - Launcher

The game launcher for the Realms of Azeroth World of Warcraft server.
One download, one click to play: it configures the client, connects you to
the server, signs you in automatically, and keeps itself and the bundled
bot-order addon up to date.

## Install

1. Download `RealmsOfAzeroth-Launcher.zip` from the
   [latest release](https://github.com/Zapgun/realms-of-azeroth/releases/latest)
2. Extract the zip anywhere (a folder of its own is best)
3. Run `Realm Launcher.exe`
4. In Settings, point the launcher at your ForeverWoW client folder

Keep everything from the zip together - the exe needs the
`data_RealmLauncher_windows_x86_64` folder and the tray dll beside it.
The launcher writes its config and logs into its own folder, so it is
portable: move the folder and everything moves with it.

## Included addon

The launcher installs and keeps up to date
[MinBotBar](https://github.com/Zapgun/MinBotBar) - a pet-bar-style row of
bot order buttons for the ForeverBots playerbot system - into the client's
`Interface/AddOns` folder. On by default; toggle it in Settings.

## Updating

The launcher checks for new releases at startup and can update itself in
place - click "Update now" when prompted and it downloads, swaps, and
restarts on its own.
