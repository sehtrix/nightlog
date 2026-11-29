NIGHT LOG - OFFLINE DREAM JOURNAL FOR iPHONE
============================================

ALREADY INSTALLED? UPDATING

A) Normal update (your icon already shows the white dotted sigil):
   Upload index.html and sw.js to your nightlog repository on GitHub
   (Add file > Upload files > Commit changes), wait a minute, then
   open Night Log, switch away from it and back.

B) Getting the new sigil icon: iPhone keeps the icon it saw when the
   app was added to the Home Screen, so the app has to be added again.
   Removing the home-screen app deletes its entries, so back up first.
   1. In Night Log: Export > JSON, range All, Dream text on >
      Save / share file > Save to Files.
   2. Upload everything from this folder to the repository: index.html,
      sw.js, manifest.webmanifest, README.txt and the four icon-sigil
      PNGs. Commit changes and wait a minute. (Old icon-serpent, icon-iris, icon-vortex,
      icon-eye and icon-orange files can stay or be deleted.)
   3. On the iPhone, press and hold the icon > Remove App >
      Delete from Home Screen.
   4. Open your address in Safari > Share > Add to Home Screen > Add.
   5. Open Night Log from the new icon > Export > Import > Choose file
      and pick the backup from step 1.

SETUP (about 10 minutes, once)

1. Unzip
   Save "Night Log app.zip" to the Files app and tap it. A folder
   called "Night Log app" appears next to it.

2. Make a free GitHub account
   Go to github.com in Safari, sign up and confirm your email.

3. Create a repository
   Tap + (top right) > New repository.
   Name: nightlog
   Visibility: Public (GitHub Pages is free only for public repos.
   Only the app's code is public. Your dreams never leave your phone.)
   Tap Create repository.

4. Upload the files
   In the new repository tap "uploading an existing file"
   (or Add file > Upload files).
   If you can't see the option, tap aA in Safari's address bar and
   choose Request Desktop Website.
   Choose your files > open the "Night Log app" folder > select all
   8 files (not the folder and not the zip) > Open.
   Scroll down and tap Commit changes.

5. Turn on GitHub Pages
   Repository > Settings > Pages.
   Under Build and deployment:
     Source: Deploy from a branch
     Branch: main, folder / (root) > Save
   Wait 1-2 minutes and refresh. Your address appears at the top:
     https://YOUR-USERNAME.github.io/nightlog/

6. Install on the iPhone
   Open that address in Safari (it must be Safari).
   Tap Share > Add to Home Screen > Add.
   Open Night Log once from the new icon while online, so it saves
   itself for offline use. After that it works in airplane mode.
   Always open it from the icon: the icon version keeps its own
   entries, separate from Safari.

7. Bring in your old entries (optional)
   From your previous copy of Night Log: Export > JSON >
   Save / share file > Save to Files.
   In the new app: Export (download icon) > Import > Choose file.
   Another journal's JSON export imports the same way.

8. Themes
   Export (download icon) > Theme at the bottom. Thirteen colour themes (Moonlit grove is the default);
   the choice is saved on this phone. The home-screen icon is the same
   in every theme.

9. Back up
   Entries live only on this phone. The app keeps two copies of them,
   so a damaged or full browser storage doesn't lose anything, but
   deleting the home-screen app deletes both. Every couple of weeks:
   Export > JSON, range All, Dream text on > Save / share file >
   Save to Files or iCloud Drive. Only that combination counts as a
   full backup. The status line at the bottom of the main screen
   turns yellow when one is due.

UPDATING THE APP LATER
Upload the changed files to the same repository, overwriting the old
ones. In sw.js, change VERSION (for example nightlog-v1 to nightlog-v2).
Open the app while online; it updates the next time you switch back
to it (or close and reopen it). Your entries stay.
