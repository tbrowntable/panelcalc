PANEL LOAD & HEAT CALC - INSTALLABLE APP
=========================================

What's in this folder
  index.html             the app
  manifest.webmanifest   app name, icon and full-screen settings
  sw.js                  makes the app work offline
  apple-touch-icon.png, icon-192.png, icon-512.png   app icons

1. Put the folder on a web server (must be HTTPS)
   Upload all files together, keeping them in one folder. Any of these work:
   - Your company web server or intranet (IIS, Apache, nginx) over https://
   - GitHub Pages (free): create a repository, upload the files,
     Settings > Pages > Deploy from branch. Address will be
     https://<account>.github.io/<repository>/
   - Netlify or Cloudflare Pages (free): drag the folder onto their deploy page.
   Note: SharePoint and OneDrive download .html files instead of running them,
   so they will not work as the host.

2. Install on iPhone or iPad
   - Open the address in Safari (not Chrome or another browser).
   - Tap Share, then Add to Home Screen, then Add.
   - Open it from the new Panel Calc icon. It runs full screen and works offline
     after the first launch.

3. Saving files on iOS
   Generate PDF, Save project, Export CSV and the BOM "not in parts library" list
   open the iOS share sheet: choose Save to Files, Mail, AirDrop and so on.
   Import Excel / CSV, Import BOM and Open project pick files from the Files app.

4. Your data
   The parts library and current project are stored on each device, inside the
   app. Every phone, iPad or computer has its own copy. To move or back up a
   library use Export CSV and Import Excel / CSV; to move a project use
   Save project and Open project (the project file also carries its parts).
   Deleting the app from the Home Screen deletes its stored data.

5. Updating the app
   Replace index.html on the server, and change the VERSION line at the top of
   sw.js to any new value (for example panelcalc-2027-01-15). Devices pick up
   the new version the next time the app is opened while online.

Design aid only. Verify results against manufacturer data, UL 508A, NFPA 79 and NEC.
