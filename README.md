# XML BRIDGE

XML BRIDGE copies a live game-stats XML feed (for example from SIDEARM Stats) to a file on your computer, over and over, so other software (scoreboard, graphics, production tools) can read it.

It is a small Windows program. No install, no PowerShell, nothing running in the background.

## Quick start

1. Download `XML-Bridge.exe` and put it somewhere you can write to (Desktop or Documents is fine).
2. Double-click it.
3. Press **Load Feed**, pick a school and sport, press **Find Games**, select the game, press **Use Selected Feed**.
4. Check **Destination File** (use **Save as...** to change it). This is the file other software will read.
5. Press **START**. The file is refreshed every few seconds until you press **STOP**.

## The window

| Control | What it does |
|---|---|
| **START / STOP** | Starts or stops copying the feed to the destination file. |
| **Currently Loaded Feed** | Shows the game being copied, for example "Florida Tech at Jacksonville [Women's Basketball]". |
| **Load Feed** | Opens the school/game picker. Disabled while running. |
| **Source URL** | The feed address. You can type or paste one (`http://` or `https://`). |
| **Destination File / Save as...** | Where the copy is written. |
| **Check for update every N seconds** | How often the feed is fetched (1 to 3600 seconds). |
| **Ignore errors for invalid data** | Keep copying even if the data is not valid XML. |
| **Data Format** | `xml` checks the data is valid XML; `raw` copies anything as-is. |
| **Current Feed Data** | A preview of the latest data received. |
| **Settings...** (top left) | Edit the table of sports and XML file names that Find Games checks. See below. |
| **Browse...** | Opens the feed as a tree (names on the left, values on the right). See below. |
| **Transmit Status** | A log of what the app is doing, including errors and retries. |

If a fetch fails, the last good file is kept and the app keeps retrying.

## Browse...

Press **Browse...** under *Current Feed Data* to open the current feed as an expandable tree, like an XML viewer. Elements have a blue icon, attributes a green one.

- It opens beside the main window and stays open while the feed runs. It refreshes every time new data arrives, keeping the parts you have expanded.
- **Refresh**, **Expand all** and **Collapse all** are at the top. The bottom line shows how many elements and attributes the feed has.
- You need a feed loaded first (press **Load Feed** or **START**). If the data is not valid XML it cannot be browsed.

## Finding games

SIDEARM Stats has no public list of schools, so XML BRIDGE has a built-in directory of 1,300+ college athletics websites and works out each school's SIDEARM folder for you.

**Adding a school from the directory (easiest)**

1. Press **Load Feed**, then **All schools...**.
2. Type part of the school's name (or website) to filter the list, then double-click the school.
3. XML BRIDGE looks for the school's SIDEARM folder: first on the school's own website, then by trying likely folder names on SIDEARM. This can take up to a minute.
4. When it is found the school is added to your list and selected. Press **Find Games**.

Not every school uses SIDEARM live stats. If the folder cannot be found, you are asked to type it in (the guess is pre-filled). Schools you add are remembered, so the lookup only happens once.

**Adding a school by hand**

- Press **Add by name...**, type any name, then the folder name. The folder is the part after `sidearmstats.com/`. Example: for `https://sidearmstats.com/jacksonville/wbball/wbbgame.xml` the folder is `jacksonville`. You can also paste a whole feed address.

**Finding the game**

- Your school list, last school and last sport are remembered between runs.
- **Find Games** checks every sport for the selected school and lists **every** address it tried. Feeds that were found are at the top; the rest are greyed out with the reason (not found, forbidden, no response, or responded but not valid XML). Hover a grey row to see the exact address. If a game uses an unusual file name, type it in **Extra file name**.

## Settings: the list of XML names

Press **Settings...** (top left) to see the table of every sport and XML file name Find Games checks on SIDEARM Stats, at `sidearmstats.com/<school>/<folder>/<file name>`.

- **Sport** is any name you like. **SIDEARM folder** is the sport's folder on SIDEARM (for example `wbball`). **XML file names** can list several names separated by commas. Leave off `.xml` and it is added for you.
- Edit any cell, or type in the empty bottom row to add a new sport or file name. **Delete selected row** removes a row.
- **Also check these file names for every sport** is a list of names tried in every sport folder (it starts as `1.xml`).
- **Reset to defaults** puts back the built-in list.
- Changes are saved when you press **OK** and used the next time you press **Find Games**. The new sports also appear in the Sport drop-down.

## Updates

XML BRIDGE checks for a newer version when it starts. If one exists it asks **Update now?**, downloads it, verifies it, replaces itself and restarts. You can also click **Check for updates** at the top right. Updates need the app to be in a folder you can write to.

## Where settings are kept

`%APPDATA%\XmlSync\` holds `settings.json` (last used options), `schools.json` (your school list) and `sports.json` (your XML names table), each with a `.bak` backup copy. Delete that folder to reset everything.

## Troubleshooting

- **"Windows protected your PC" or an antivirus warning.** The app is not code-signed, so Windows and some antivirus programs distrust new, unsigned programs. Click **More info**, then **Run anyway**. If an antivirus quarantines it, restore it and add an exclusion, or report it as a false positive to the vendor.
- **A school's folder could not be found.** It may not use SIDEARM live stats, or its folder name is different from the guess. If you know the feed address, use **Add by name...** and paste it.
- **No feeds found.** Check the folder name, make sure that sport is actually live on SIDEARM, or try an **Extra file name**.
- **An https:// address does not work.** Update to the latest version. It needs Windows 10 or 11 (or .NET Framework 4.x with TLS 1.2).
- **The update failed.** Move the app to your Desktop or Documents and try again, or download the newest `XML-Bridge.exe` from the project's Releases page.

## For the maintainer

See `PUBLISHING.md` for how to publish a new version. In short: create a GitHub release with a higher version tag and upload `XML-Bridge.exe` and `XML-Bridge.exe.sha256`.

## Requirements

Windows 10 or 11 (uses the .NET Framework that comes with Windows). Network access to the feed.
