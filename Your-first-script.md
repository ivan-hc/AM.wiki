# Guide: your first script to install or download Applications using "AM"
In this guide I'll try to explain how a script needed to install a program in "AM" works, the way you can create your own. Some templates are already available using the `-t` (or `template`) option, this way:

    am -t $your-app
Where `$your-app` is the name of the program you want to create a script for.
The command will generate a script named `YOUR-APP.AM`, I wrote the availability of a ".AM" extension to prevent overwriting of files on your desktop with the same name of the script you want write, you can safelly remove it.

If you open the script, you can read some uppercased parts that you must replace manually (ICON, LAUNCHER, URL...).

Keep reading to understand how each script works and how you can write one from scratch.

## 1) Create the directory of your program in /opt
This is a normal shell script, so add the shebang:

    #!/bin/sh
The name of the program, this way:

    APP=your-app
And finally create a place where the program will be placed, in /opt:

    mkdir /opt/$APP
    cd /opt/$APP

## 2) Create the "remove" script
This part is the most important because we must be ready to remove everything that will be installed or, in case of errors, not installed, with or without "AM". The `remove` script must contain the exact location of everything this script will generate, this way:

    echo '#!/bin/sh' >> /opt/$APP/remove
    echo "rm -R -f /usr/share/applications/$APP.desktop /opt/$APP /usr/local/bin/$APP" >> /opt/$APP/remove
In this script abowe we have a launcher `$APP.desktop` in `/usr/share/applications`, a link `$APP` in `/usr/local/bin` and obviusly the directory `$APP` we have created in /opt (see STEP 1).
Made the `remove` script executable:

    chmod a+x /opt/$APP/remove
From now, in case you wanto to uninstall the program or solve a broken installation with your script, it is possible to execute the `remove` script with the `am -r $YOUR-APP` or the `sudo /opt/$YOUR-APP/remove` commands.

## 3) Create a temporary folder
For any operation, for example building a file or replacing an existing one during an update, it is a good practice to create a temporary folder "/ tmp" where you can perform all operations, then:

    mkdir tmp
    cd tmp

## 4) Your program
Finally we can dedicate ourself to the real program. We can download it from an URL or compile it using "whatever" we have installed on our host (`wget` and `curl` to download it from an URL, but also `tar` or `ar` to uncompress .tar and .deb packages, or `make` or any other compiler if you want to compile it from scratch). This part is at your complete discretion.

I can only suggest my most used procedures.

#### Example1: download the lates version, always
This is the easier way because we are downloading a ready to use program from somewhere, for example, if we have an AppImage on a GitHub repository, this command will download a file ending with the `.AppImage` extension:

    wget https://github.com/$(wget https://github.com/$USER/$REPOSITORY/releases/latest -O - | egrep '/.*/.*/.*AppImage' -o)
If there is also an external `.zsync` file needed to update the program, add this command:

    wget https://github.com/$(wget https://github.com/$USER/$REPOSITORY/releases/latest -O - | egrep '/.*/.*/.*AppImage.zsync' -o)
In case we have an updatable AppImage that uses "appimageupdatetool", we can download one from the main repository and rename it as `updater` in `/opt/$APP`, this way:

    wget https://github.com/AppImage/AppImageUpdate/releases/download/continuous/appimageupdatetool-x86_64.AppImage -O updater
If the AppImage have not an official way to be updated, we have to create a text file where the name of the downloaded file is stored. Being this the only file stored in /opt, we can proceed this way:

    version=$(ls /opt/$APP/tmp)
    echo "$version" >> /opt/$APP/version
