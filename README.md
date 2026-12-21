# Oakhollow and Beyond: playtest builds

Thanks for playtesting! Grab the newest build from **[Releases](https://github.com/khorvatin/oakhollow-playtest/releases/latest)**.

- **Windows:** download `Oakhollow-and-Beyond-Windows.zip`, unzip it (right-click > Extract All), and run `JourneyOfTheWoodElf.exe`. Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
- **Mac:** download `Oakhollow-and-Beyond-Mac.zip`, unzip it, and drag **Oakhollow and Beyond** into Applications. The build isn't notarized by Apple yet, so macOS blocks it the first time:
  - If it says the app **"can't be opened"** or Apple **"could not verify"** it: open System Settings > Privacy & Security, scroll down, click **Open Anyway**, and confirm.
  - If it says the app **"is damaged"**, or Open Anyway doesn't appear: open Terminal and paste
    `xattr -dr com.apple.quarantine "/Applications/Oakhollow and Beyond.app"`
    then open the app again. (This only removes the "downloaded from the internet" flag from this one app.)
- **Linux:** download `Oakhollow-and-Beyond-Linux.tar.gz`, unpack it, and run `./JourneyOfTheWoodElf.x86_64`.

## Known issues

- Music doesn't start on the first level until your first fight or level change.
- The program file still has the game's old working name, JourneyOfTheWoodElf.
