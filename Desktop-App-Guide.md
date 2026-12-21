# Desktop App Guide

How to use the XEL9-C desktop app. Button and menu names are written as the app shows them in English. For terminal use, see the [Command-Line Guide](Command-Line-Guide).

## Window layout

- The top bar shows your computer (model, CPU, memory, graphics). The gear at the top right opens [Settings](#settings).
- The side menu has: **Smart Scan**, **Dashboard**, **System cleanup**, **Space map**, **Remove programs**, **Tools** and **Activity**. The app opens on Smart Scan. The button at the bottom folds the menu.
- You can go to another menu while a scan runs. When you come back, the screen is as you left it. A dot in the menu shows progress and new results.
- The app uses plain words: a scan looks for things, an item is one thing that can be cleaned, a group is a set of identical files.
- The arrow icon next to a folder or file opens its place in Finder (Explorer on Windows, your file manager on Linux).
- Long lists show 200 entries at a time. Click **Show more** for the rest.
- Every clean, move to Trash, turn off, remove or empty asks you to confirm in the same kind of window. The default choice is always to go back.
- Dark theme is the default. You can change it in Settings → Display.

## Smart Scan

Click **Smart Scan** to check everything with recommended settings. A scan never deletes anything.

It looks at: recommended cleanup items, privacy traces, risky startup items, large files (500 MB or more), duplicate files (1 MB or more), empty folders and memory. Large files, duplicates and empty folders are searched only in your own folders (Documents, Downloads, Pictures and the like), not in app data, so the scan takes seconds. Use [Tools](#tools) to search your whole home folder.

Results come in two groups:

- **Fine to clean as they are:** recommended items, already ticked.
- **Look and choose:** privacy traces, startup items, large files, duplicates, empty folders, memory. Nothing here is ticked for you except what is safe to keep. For duplicates, one file in every group is always kept.

Open **Details** on a card to tick or untick single items. Each card says why it was found. When you click **Clean**, you are asked to confirm, and the app shows how much space it will free. It then cleans, turns off the startup items you picked, and moves files to the Trash. The finish screen shows your free disk space before and after, and the space freed by kind. Files moved to the Trash only free space after you empty the Trash.

## Dashboard

The Dashboard shows the cards from the last scan: space to clean, privacy traces, startup items and duplicate files, with the time of each number. **Find things to clean** scans caches, temporary files, logs and privacy traces and takes you to System cleanup. Below, the **Computer status** line says "good" or what needs a look (low disk space, low memory, weak battery, high temperature). The tools row opens the space map, large files, duplicates, empty folders, startup items, remove programs and activity.

## System cleanup

Click **Scan** to look for things to clean.

- The left side is a tree of groups: system, browsers, AI tools, privacy and developer tools. Results appear as they are found.
- Each item has a risk level, **Recommended**, **Optional** or **Caution**, and a size. Under the name is a one-line plain explanation of what it is and what happens if you remove it.
- Recommended items are ticked at the start. Privacy and developer-tool items you must tick yourself.
- Click an item to see more on the right. **Details (places and files)** shows the places and some of the files to be removed. Privacy items never show file names.
- **Recommended only**, **All except caution** and **Pick none** change many ticks at once.
- **AI tools:** caches of Claude, ChatGPT, Codex, Gemini and Cursor. Chats, sign-ins and settings are left alone. Hugging Face and Ollama models are marked Caution and must be picked by hand.
- **Old installers:** installer files in Downloads that are more than 30 days old (.dmg, .pkg, .msi, setup .exe and so on). They are moved to the Trash, not deleted.
- **Exclude:** next to each place and file there is an **Exclude** button. Excluded things are still found but shown as excluded, and are never removed. Undo this in Settings → Clean.
- Click **Clean** at the bottom to clean what is ticked. You can **Cancel** at any time. When it ends you see the space freed, the number of items and the time. The screen stays until you click **Home**. If something was skipped, you see how many and why. **View activity** opens the record.
- Temporary folders (Windows `%TEMP%`, Linux `/tmp`): only files not changed for more than 7 days are cleaned. A folder is removed as a whole only if everything in it is old and it holds no project (`.git`, `package.json`, `*.sln` …). Otherwise the whole folder is kept.

### When the scan is blocked

If some places could not be scanned because of missing permission, the results say they may be smaller than the real amount, and **View N permission problems** lists the folders. After a clean, files that could not be removed are listed the same way. Each path has a button to open it. The top of the window says what to do (grant Full Disk Access on macOS, or reopen as administrator on Windows). Privacy items show only counts.

### Things in use

- **A browser is running:** the item is shown as "running" and you can still pick it. When you click **Clean**, a window lists the programs to close.
  - **Quit all and clean:** asks the programs to close (they may ask you to save), then cleans. If something does not close within 10 seconds you are shown its name, and you must click **Force quit and clean** to force it. After the clean the programs are opened again. Chrome, Edge, Brave, Whale and Chromium get their tabs back. Safari and Firefox follow their own "reopen windows" setting.
  - **Clean anyway:** leaves the program running and cleans caches only. Files the program has open, history and cookies are kept, and the finish screen lists them as "in use".
  - **Close:** nothing is cleaned.
- **AI apps are never closed.** If one is running, the app keeps the files in use and cleans only caches older than 7 days.
- **Needs administrator rights:** items such as the DNS cache or Windows system temp files are cleaned together with the rest. They need one permission prompt (a macOS password or Windows UAC), and only those items get the rights.
- A file that changed after the scan, is in use or has no permission is skipped. Everything else is cleaned.

## Protecting XEL9 Office data

XEL9 Office (office.xel9.com) keeps documents inside your browser, not on a server. So XEL9-C **never** deletes the website data folders (IndexedDB, Local Storage, service workers) of browsers and web-view apps, whatever the cleanup item says. Results show "XEL9 Office protected" with the size of Office documents found per browser.

Cookie cleanup keeps your XEL9 Office sign-in. To clear it once as well, choose **Also remove this time** in the note on the result. You may have to sign in to Office again. Files ending in `.x9od`, `.x9os`, `.x9odt` and `.x9ost` are shown as XEL9 Office documents in large and duplicate results and are never picked automatically.

## Space map

Shows your home folder as a folder tree. Click the arrow to open or fold a folder. The bars show size compared with the biggest folder. Click a folder to see its size, file count, folder count and place on the right, and its share of the parent folder at the bottom. **Show in Finder** (Explorer on Windows) opens it. Deep folders are measured when you open them. The space map never deletes anything. It does not cross to other disks, and hard links are counted once.

A treemap shows the folders inside the chosen folder as boxes sized by space. On macOS it also tells you how many Time Machine local snapshots there are and what "System Data" means. It only explains; it never deletes snapshots.

## Tools

### Large files

Pick a size and how long a file has not changed, then click **Search**. You can change where it looks. Tick files and click **Move to trash**, then confirm. You can restore them from the Trash (**Open Trash** on the finish screen). More than 2,000 results show the biggest 2,000 and tell you the total. Key, settings and mail folders are not listed. Files that exist only in OneDrive or iCloud are marked **Cloud only** and are not counted as space you would gain. **Ignore** hides a file from later searches (undo in Settings → Clean).

### Duplicate files

Files with identical content are shown in groups. **Keep newest only** ticks all but the newest file in each group. **At least one file in every group is always kept.** Right before moving, the app compares the files again, and a group that changed is left alone. Photos (jpg, png, gif, webp, bmp, and heic on macOS) show a preview.

### Empty folders

Finds folders with nothing inside. Hidden folders, app data, app bundles and standard folders such as Desktop and Documents are left alone. The folders are checked again just before they are moved to the Trash.

### Startup items

Lists programs that start when you sign in, with on/off state and warning signs (runs from a temporary folder, hidden PowerShell, no signature and so on). A maker name is shown only when it comes from a trusted signature; otherwise you see "signed · maker unknown", "unsigned · maker unknown" or "signature does not match".

- Your own items can be turned off with **Turn off**. Nothing is deleted, and **Turn on again** brings it back. System items are view-only.
- Windows: scheduled tasks are listed. Tasks of this account can be turned off and on. Items for all accounts and tasks of other accounts or with administrator rights can be turned off when you run XEL9-C as administrator (Windows' own tasks are excluded). **View boot time** shows how long the last boot took and which programs slowed it.
- macOS: app login items are turned off in System Settings → General → Login Items. **Open Login Items** opens that page.
- Linux: your own systemd units (including timers) and your own crontab lines can be turned off and on. Running ones are not stopped; the change takes effect at the next sign-in. System units and `/etc/cron*` are view-only. **View boot time** is available.

### External drives

Lists connected external drives (USB, Thunderbolt, SD cards). **Eject** works like Finder's eject or Windows' "Safely remove hardware". If a program has a file open, the drive is not ejected and the program is named. The app never forces an eject.

**Clean** looks only for junk left by other computers: `.DS_Store`, `Thumbs.db` and `._` files whose original file is gone. System folders are not entered. Read-only drives and Time Machine backup drives are not cleaned. This does **not** use the Trash, so you are asked once more before deleting. The drive's own Trash is not emptied.

### Software update

Shows new versions reported by your package manager (Windows: winget, macOS: Homebrew, Linux: APT, DNF, Flatpak) and updates only what you pick, one at a time. The list is read again only when you click **Check again**, and read once more right before updating. The app does not add sources or turn off signature checks. APT and DNF ask for administrator rights. With winget, the maker's license terms are accepted for you, and the confirm window says so. Updates cannot be undone.

### Privacy settings

- **Windows:** turn off only what you pick: advertising ID, tailored experiences, language list for websites, app launch tracking, suggestions in Settings and Start, tips, lock screen ads, inking and typing data, diagnostic data (required only, needs administrator) and activity history (needs administrator). The old value is saved so **Restore** can bring it back. Values changed by someone else since, and settings managed by an organization, are not touched.
- **macOS:** opens the System Settings pages for Analytics and Apple advertising.

### Saved Wi-Fi

Shows wireless networks this computer remembers and removes the ones you pick. **Removing also removes the password and it cannot be restored.** The network you are connected to, work and school (802.1X) networks and ones whose state is unknown are left out of **Select all not connected**, and a warning appears if you pick them anyway. macOS asks for your administrator password.

### Windows services

Lists a fixed set of services that are only useful when you use that feature (fax, offline maps, retail demo, Media Player sharing, Xbox, Insider, parental controls, phone) and are set to start automatically. Nothing is ticked for you. Picked services are set to **manual**: they are not stopped or disabled, and Windows starts them when needed. Needs administrator rights. **Restore** puts the old start type back while it is still manual.

### Registry

This is not a registry "cleaner". It only finds **App Paths** entries that point to a program that has been removed, on a fixed drive that exists. Entries on USB or network drives are not treated as broken. The whole key is saved before it is removed, and if a value cannot be read, nothing is changed. **Restore** recreates the key if it is still missing. System, service, COM and policy keys are never touched. Machine-wide entries need administrator rights.

## Remove programs

Lists installed programs (search by name). XEL9-C and system apps are not shown. Each entry shows the maker, read from the program's signature (on macOS only when it is an Apple-issued certificate; on Windows it is what the program itself registered).

- Pick a program and the app finds leftover files and folders and shows why it thinks each belongs to it. Only **sure** ones (matching app ID, registered install folder, Start menu folder) are ticked. **Name only** matches may belong to another app and must be ticked by you. Company-wide folders and folders shared with other programs are never ticked.
- **Remove**, then confirm. On macOS the app goes to the Trash. On Windows the program's own uninstaller runs; follow its window. The leftovers go to the Trash only after the removal finished. If it fails or is cancelled, nothing else is touched. The registry is left to the uninstaller.
- If the maker has its own uninstaller next to the app (macOS, same signing team), **Open uninstaller** is offered first. Use it for drivers and background services.
- If the program is running, **Quit and remove** asks it to close. If it does not respond, you must confirm **Force quit and remove**.
- macOS also moves the app's own preferences and sandbox folder to the Trash.
- Removing a browser lists its **profile** (history, passwords, site data) as leftover. It is not ticked, and it warns you if XEL9 Office documents are inside. If you pick it, it goes to the Trash.
- **Leftovers of deleted apps (macOS):** the first row of the list finds caches, settings and logs left after you dragged an app to the Trash. Only things whose maker has no app, plugin or driver anywhere and that have not changed for 90 days are shown. Nothing is ticked.

## Recovery archive

Optionally, logs and developer-tool caches can be compressed, encrypted and kept for 1, 7 or 30 days before they are deleted. You can restore them in that time, and the compressed space is freed right away. The archive is made and opened by our compression app **XEL9-Z (0.6.0 or later)**.

Open Settings → **Archive** to see whether XEL9-Z is installed. If not, **Download XEL9-Z** gets the official installer (it is not installed for you). Then turn on "Archive before cleaning" (off by default). Browser and AI-app caches are not archived by default because the apps rebuild them; there is a switch for that. Privacy traces such as history and cookies are never archived.

Files are deleted only after they were archived. If archiving fails, the file stays. **Restore** puts files back where they were (a file with the same name is left alone). **Empty now** asks first. **View archive** lets you browse the files as a folder tree and restore only the ones you pick.

## Menu bar icon

Turn it on in Settings → General. It adds an icon to the menu bar (Windows: notification area). Close the window and only the icon stays. Right-click opens a menu with **Open XEL9-C**, **Smart Scan**, **Check for updates** and **Quit**. Left-click opens a panel with:

- a **Computer status** line (good, or what needs a look),
- cards for disk, memory, CPU (with GPU and temperature), battery (charge, health, cycle count) and network speed,
- every connected disk with an eject button (⏏) for external drives, or **Eject all**,
- the last scan summary, and **Smart Scan**, **Open** and **Quit**.

Memory **Optimize** frees what can be freed right now when you press it, never by itself. On macOS it runs the system's `purge` after asking for your password. On Windows it trims the working memory of your own apps. It shows free memory before and after, and again one minute later, and waits 10 minutes before doing it again. If memory is plentiful it tells you there is no need. Below it, the apps using the most memory have a **Quit** button (a normal quit; press again to force if it does not respond).

You get a notice once if you have not cleaned for more than a week, and once a day if free space on the startup disk is below 10 GB or 10%. Turn these off in Settings → Notifications.

## Activity

Records cleans, items moved to the Trash, startup items turned off and on, setting changes and archive restores or empties, with the time. Only your account can read the file. Open a clean to see, per item, how many were removed, the size, how many were archived, and why anything was skipped. File names are never recorded for cleanup items. Moves to the Trash from large files, duplicates and empty folders keep the first 100 places, each with a button to open it, and **Open Trash** shows where to restore (macOS "Put Back", Windows "Restore").

## Settings

Tabs in order: General · Clean · Privacy · Archive · Display · Notifications · Updates · Advanced · About.

| Tab | What it has |
|---|---|
| General | Menu bar icon, start at sign-in, ask for administrator rights at startup (Windows), startup permission guide (macOS) |
| Clean | Excluded places and files (**Add folder**, remove from the list), ignored items |
| Privacy | Sites to stay signed in to. Cookie cleanup keeps these sites (including subdomains) and sign-in cookies embedded in them. When you add a site, the sign-in domains it shares (for example youtube.com → google.com) are added too |
| Archive | XEL9-Z check and download, archive on/off, days, browser caches, the list of archives (restore, **Empty now**) |
| Display | Language, theme (Dark (default), Light, Auto (system setting)), motion on/off |
| Notifications | Reminder to clean, low-disk notice, help to allow notifications on your system, **Send a test notification**, **Open notification settings** |
| Updates | Check for updates when the app starts (off by default), **Check now** |
| Advanced | CPU use (threads; "auto" uses 1 on a Windows hard disk), background mode, details for each `x9c` command, **Show diagnostic text** |
| About | Version, copyright, website, third-party licenses, where to get the real XEL9-C and who signs it (beware of fakes) |

**Show diagnostic text** shows the text you can attach when you report a problem before you save it as `xel9-c-diag.txt` in Downloads. Your home path and user name are hidden, and nothing is sent anywhere.

The app comes in 12 languages: Korean, English, Japanese, Simplified and Traditional Chinese, Spanish, French, German, Brazilian Portuguese, Russian, Italian and Vietnamese. Sentences missing in a translation show in English.

## Light on resources

On a Windows hard disk, scans use one thread so the PC stays usable. Progress is shown a few times a second. Closing the window drops the last scan from memory. Motion on screen is light and turns off with the Motion setting or your system's "reduce motion".

## Updates

See [Installation and Updates](Installation-and-Updates#updating). Update checks are off by default. If you leave them off, the app never connects to the internet.
