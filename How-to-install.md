### Short Install

* Copy the fullsize folder to /usr/local/ispconfig/web/themes/ (default path)
* Optionnaly change logos inside images/ folder
* Choose the theme through Tools/Interface settings

---

### Detailed Linux CLI Install

 1. Find your ISPConfig root folder, in this doc we keep the commonly used `/usr/local/ispconfig` folder.

    Then go to the `interface/web/themes/` subfolder :+1: 

    `cd /usr/local/ispconfig/interface/web/themes/`

 2. Clone this GitHub repo.

    `git clone https://github.com/l3dlp/fullsize-ispconfig-theme.git`

 3. Move the content in the ISPConfig templates folder.

    `mv fullsize-ispconfig-theme/fullsize/ ./`

 4. Give the correct user and group rights to your new folder, generally:

    `chown -Rf ispconfig.ispconfig /usr/local/ispconfig/interface/web/themes/fullsize/`

 5. Delete your install folder:

    `rm -Rf fullsize-ispconfig-theme/`
