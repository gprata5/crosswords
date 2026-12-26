DAILY CROSSWORDS - installable web app
======================================

What's in this folder
---------------------
index.html             The app itself
manifest.webmanifest   Name, colours and icons used when it's installed
sw.js                  Service worker: lets it load instantly and work offline
*.png                  Home-screen icons

Keep all of these files together, side by side. The app only installs when it is
served over https (not opened as a file on your computer).


Option 1: Netlify Drop (easiest, free, about 2 minutes)
-------------------------------------------------------
1. Unzip this file on a computer.
2. Go to https://app.netlify.com/drop and sign up (free).
3. Drag the unzipped "crosswords" folder onto the page.
4. You get a web address like https://something.netlify.app
   You can rename it under Site configuration > Change site name.
5. Link to that address from your Learning Gems site.

Option 2: GitHub Pages (free)
-----------------------------
1. Create a public repository on github.com, e.g. "crosswords".
2. Add file > Upload files, and select all 8 files.
3. Settings > Pages > Deploy from branch > main / root > Save.
4. After a minute it's live at https://YOUR-NAME.github.io/crosswords/

Option 3: Your own website host
-------------------------------
If gemmaprata.com is on a host where you can upload files (e.g. by FTP or a
file manager), upload the folder, e.g. to gemmaprata.com/crosswords/.
Note: Google Sites, Wix and Squarespace can't host these files directly, and
an app embedded inside one of their pages can't be installed. With those,
host the app using option 1 or 2 and add a button or link to it.


How people install it
---------------------
iPhone / iPad (Safari): tap Share, then "Add to Home Screen".
Android (Chrome): tap the "Install" banner in the app, or menu > Install app.
Computer (Chrome / Edge): click the install icon in the address bar.


Updating the app later
----------------------
1. Replace index.html with the new version.
2. In sw.js, change VERSION (e.g. 'lg-crosswords-v3' to 'lg-crosswords-v4').
3. Upload both. Players get the update the next time they open the app
   (sometimes the time after that).


Adding more clues
-----------------
The clue lists are near the top of the script in index.html (QUICK, CRYPTIC and
THEMES), one ANSWER|Clue per line. Add new ones at the end of a list. No clue
comes back until its whole list has been used, so longer lists mean longer gaps.
Changing a list reshuffles the schedule from 27 December 2026 on, so saved
progress on puzzles since then starts afresh.
