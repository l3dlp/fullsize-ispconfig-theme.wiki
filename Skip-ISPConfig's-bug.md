_Forget the "always default" ISPConfig's bug_

 1. Go to your templates folder:

    `cd /usr/local/ispconfig/interface/web/themes/`

 2. Change the default folder's name:

    `mv default isp_default
    mv default_64_navimg isp_default_64_navimg
    mv default_combobox isp_default_combobox
    mv default_no_navimg isp_default_no_navimg`

 3. Create a symbolic link to your FullSize folder:

    `sudo -u ispconfig ln -s fullsize/ default`

And now your FullSize theme is and will stay your default template, even on login screens.