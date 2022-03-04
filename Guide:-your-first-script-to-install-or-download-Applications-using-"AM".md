In this guide I'll try to explain how a script needed to install a program in "AM" works, the way you can create your own. Some templates are already available using the `-t` (or `template`) option, this way:

    am -t $your-app
Where `$your-app` is the name of the program you want to create a script for.
The command will generate a script named `YOUR-APP.AM`, I wrote the availability of a ".AM" extension to prevent overwriting of files on your desktop with the same name of the script you want write, you can safelly remove it.

If you open the script, you can read some uppercased parts that you must replace manually (ICON, LAUNCHER, URL...).

Keep reading to understand how each script works and how you can write one from scratch.

# 1) Create the directory of your program in /opt
This is a normal shell script, so add the shebang:

    #!/bin/sh
The name of the program, this way:

    APP=your-app
And finally create a place where the program will be placed, in /opt:

    mkdir /opt/$APP
    cd /opt/$APP

# 2) Create the "remove" script
This part is the most important because we must be ready to remove everything that will be installed or, in case of errors, not installed, with or without "AM". The `remove` script must contain the exact location of everything this script will generate, this way:

    echo '#!/bin/sh' >> /opt/$APP/remove
    echo "rm -R -f /usr/share/applications/AM-$APP.desktop /opt/$APP /usr/local/bin/$APP" >> /opt/$APP/remove
In this script above we have a launcher `AM-$APP.desktop` in `/usr/share/applications` (since the 2.5.0 release, the name of each launcher will start with "`AM-`" to prevent conflicts with programs installed in parallel from other sources), a link `$APP` in `/usr/local/bin` and obviusly the directory `$APP` we have created in /opt (see STEP 1).
Make the `remove` script executable:

    chmod a+x /opt/$APP/remove
From now, in case you wanto to uninstall the program or solve a broken installation with your script, it is possible to execute the `remove` script with the `am -r $YOUR-APP` or the `sudo /opt/$YOUR-APP/remove` commands.

# 3) Create a temporary folder
For any operation, for example building a file or replacing an existing one during an update, it is a good practice to create a temporary folder "/ tmp" where you can perform all operations, then:

    mkdir tmp
    cd tmp

# 4) Your program
Finally we can dedicate ourself to the real program. We can download it from an URL or compile it using "whatever" we have installed on our host (`wget` and `curl` to download it from an URL, but also `tar` or `ar` to uncompress .tar and .deb packages, or `make` or any other compiler if you want to compile it from scratch). This part is at your complete discretion.

I can only suggest my most used procedures.

#### Example1: download the lates version, always
This is the easier way because we are downloading a ready to use program from somewhere, for example, if we have an AppImage on a GitHub repository, this command will download a file ending with the `.AppImage` extension:

    wget https://github.com/$(wget https://github.com/$USER/$REPOSITORY/releases/latest -O - | egrep '/.*/.*/.*AppImage' -o)
If there is also an external `.zsync` file needed to update the program, add this command:

    wget https://github.com/$(wget https://github.com/$USER/$REPOSITORY/releases/latest -O - | egrep '/.*/.*/.*AppImage.zsync' -o)
In case we have an updatable AppImage that uses "appimageupdatetool", we can download one from the main repository and rename it as `updater` in `/opt/$APP`, this way:

    wget https://github.com/AppImage/AppImageUpdate/releases/download/continuous/appimageupdatetool-x86_64.AppImage -O updater
If the AppImage have not an official way to be updated, we have to create a text file where the name of the downloaded file is stored. Being this the only file stored in ./tmp, we can proceed this way using the `ls` command:

    version=$(ls /opt/$APP/tmp)
    echo "$version" >> /opt/$APP/version
Now we have a point of reference to check the availability of a file with the same name in the same link from which we downloaded the current one (see STEP 6).

#### Example2: download and uncompress a .deb file
To download a .deb package we can use the same procedure we have just seen in the Example1, but we also have an useful tool named `pkg2appimage` that can help us in finding some packages we cannot download normally, for example, this is the command we use to download the official "Brave Browser":

    wget https://raw.githubusercontent.com/ivan-hc/AM-application-manager/main/tools/pkg2appimage
    chmod a+x ./pkg2appimage
    echo 'app: brave
    ingredients:
      package: brave-browser
      dist: stable
      sources: 
        - deb https://brave-browser-apt-release.s3.brave.com stable main' >> recipe.yml
    ./pkg2appimage ./recipe.yml
The first command downloads a customized version of the `pkg2appimage` original script I have edited to download these packages, once it has made executable (line 2) I have created a `recipe.yml` file (from line 3 to 8) containing the instructions that `pkg2appimage` must read (line 9) to create the AppDir.

More details on how to use "pkg2appimage" at https://github.com/AppImage/pkg2appimage


In any case we can use the trick we have seen before to get the name of the latest version of the .deb package, like this:

    underscore=_
    mkdir version
    mv ./$APP/$APP$underscore*.deb ./version/
    version=$(ls /opt/$APP/tmp/version)
    echo "$version" >> /opt/$APP/version
The line 1 is used to prevent some errors while reading the name of the file in the line 3, the line two will create a subdirectory named "version" where the main .deb package of `$your-app` will be stored (just in case there are several packages downloaded by `pkg2appimage`), that package's complete name will be the version (lines 4 and 5).

However, not always we have the needings of download several packages. If the .deb package is easier to download, we can use `wget` and `ar` instead, this way (here OcenAudio):

    wget https://www.ocenaudio.com/downloads/ocenaudio_mint64.deb
    ar x ./*.deb
    tar -xf ./*tar.xz
In any case, the next step is to move all the main files to /opt/$APP.
From an AppDir (if you want not to convert it to an AppImage, here "Brave Browser"):

    cd ..
    mv ./tmp/brave/brave.AppDir/opt/brave.com/brave/* ./
From an extracted .deb package (here OcenAudio):

    mv ./tmp/opt/ocenaudio/* ./
    cp ./tmp/usr/share/icons/hicolor/128x128/apps/ocenaudio.png ./
The line two can also take the icon from the extrated package.

#### Example3: download and uncompress a .tar archive
This step is easier:

    tar xf ./*.tar.zst;
    rm ./*.tar.zst;
    cd ..
    mv ./tmp/opt/$APP/* ./
The line 2 will remove the archive, because when we go back from /opt/$APP/tmp to /opt/$APP (line 3) we can move all the content from the exact path to /opt/$APP (line 4).

#### Example4: compile a program from scratch
Compiling is not so easy because more often you need several programs installed on your system before proceeding, here is the example on how I wrote the (experimental) script for GLIBC (any version available on this repository):

    wget http://ftp.gnu.org/gnu/glibc/$APP.tar.gz
    tar zxvf $APP.tar.gz
    cd $APP
    mkdir build
    cd build
    ../configure --prefix=/opt/$APP
    make -j4
    sudo make install
Download (line 1) and uncompress (line 2) the archive and enter the extracted folder (line 3), following the inbuilt instructions, I have to create and enter a "build" directory (lines 4 and 5) and execute the `configure` script with an option (in this case to set a prefix, line 6), I had `make` (line 7) on my host, but during my tests I had to install other compilers and dependences like `bison`, so read the instructions while you tri to compile a software, you can get errors. Root privileges are required too in this case (line 7).

## End of the examples, and now?
Obviousily there are several other examples I can do and you can do too, all depend on your knowledges.

Now all you need to do is to remove the temporary folder:

    rm -R -f ./tmp

*SPOILER ALERT*: this is the end of the more complicated part of this script. From now all is easier.

# 5) The link in $PATH
The link to a $PATH must be the same listed in the `remove` script, in our example, at STEP 2 we have our link in `/usr/local/bin`, so:

    ln -s /opt/$APP/$APP /usr/local/bin/$APP
You can detect your $PATH on the system by running the command `echo $PATH`, on my system they are `/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games`, all are separated each other by a `:` 

# 6) The AM-updater script
`AM-updater` is a script needed by the `-u` option to update in bulk all the programs (`am -u`) or one by one (`am -u $your-app`), and substantially it is the copy of the STEP 4 of this guide (in the case of non-updatable programs) but with instructions to check a new version of a program.
To made your main script creating the AM-script, replace the word `UPDATER` from ONLY ONE of the following functions:

    echo 'UPDATER'' >> /opt/$APP/AM-updater
    chmod a+x /opt/$APP/AM-updater
or

    cat > /opt/$APP/AM-updater <<\EOF
    UPDATER
    EOF
    chmod a+x /opt/$APP/AM-updater

Here are some examples.

#### Example1, check version from a binary (Brave Browser)
In this script we have to compare the version of the binary (line 1) fith the one available on a website (line 2 and 3):

    #!/bin/sh
    version=$(exec /opt/'$APP'/brave --version | grep -Eo "[+-]?[0-9]+([.][0-9]+)?+[+-]?[0-9]+([.][0-9]+)?")
    url="https://brave.updatestar.com/"
    if curl -L -s $url | grep -ioF "$version" 1>/dev/null; then
      echo "Update not needed, exit!"
    else
      notify-send "A new version of '$APP' is available, please wait!"
      mkdir /opt/'$APP'/tmp
      cd /opt/'$APP'/tmp
      wget https://raw.githubusercontent.com/ivan-hc/AM-application-manager/main/tools/pkg2appimage
      chmod a+x ./pkg2appimage
      echo "app: brave
    ingredients:
      package: brave-browser
      dist: stable
      sources: 
        - deb https://brave-browser-apt-release.s3.brave.com stable main" >> recipe.yml;
      ./pkg2appimage ./recipe.yml
      cd ..
      mv --backup=t ./tmp/brave/brave.AppDir/opt/brave.com/brave/* ./
      rm -R -f ./tmp ./*~
    fi

#### Example2, version from a file (Inkscape)
In this example, the version was previously printed in a /opt/$APP/version file we have created in the STEP 4 (line 2), it will be compared with the one available on the main site of the project (lines 3 and 4): 

    #!/bin/sh
    version0=$(cat /opt/inkscape/version)
    url='curl -fsJL https://inkscape.org/release/  | grep "<title>" | grep -o -e "[0-9.]*'
    if curl -L -s $url | grep -ioF "$version0"; then
      echo "Update not needed, exit!"
    else
      notify-send "A new version of inkscape is available, please wait!"
      mkdir /opt/inkscape/tmp
      cd /opt/inkscape/tmp
      downloadURL="https://inkscape.org$(curl -fs https://inkscape.org$(curl -fsJL https://inkscape.org/release/  | grep "/release/" | grep en | head -n 1 | cut -d '"' -f 6)gnulinux/appimage/dl/ | grep "click here" | cut -d '"' -f 2)"
      wget $downloadURL
      cd ..
      if test -f ./tmp/*mage; then rm ./version
      fi
      version=$(curl -fsJL https://inkscape.org/release/  | grep "<title>" | grep -o -e "[0-9.]*")
      echo "$version" >> /opt/inkscape/version
      mv ./tmp/*mage ./inkscape
      chmod a+x /opt/inkscape/inkscape
      rmdir ./tmp
    fi

I have chosen "Inkscape" for this example, but there are a lot of projects that have an easier and more human-readable AM-updater script that works the same way, for example LibreOffice Daily:

    #!/bin/sh
    version0=$(cat /opt/'$APP'/version)
    url="https://libreoffice.soluzioniopen.com/daily/86/"
    if curl -L -s "$url" | grep -ioF $version0 ; then
      echo "Update not needed, exit!"
    else
      notify-send "A new version of '$APP' is available, please wait!"
      mkdir /opt/'$APP'/tmp
      cd /opt/'$APP'/tmp
      wget -r -erobots=off -l1 -np -A LibreOfficeDev-*0*.standard.help-x86_64.AppImage -nd https://libreoffice.soluzioniopen.com/daily/86
      cd ..
      version=$(ls /opt/'$APP'/tmp)
      if test -f ./tmp/*mage; then rm ./version
      fi
      echo "$version" >> ./version
      mv ./tmp/*.AppImage ./'$APP'
      chmod a+x ./'$APP'
      rm -R -f ./tmp
    fi
DISCLAIMER, I know that LibreOffice Daily has its own .zsync file, but this was the faster way I've found when the main server had problems.

#### Example3, AppImages with zsync
In this example, I have to download a more recent version of the *.zsync file available (line 5) to update, this will be moved to the main directory (line 7) and will be executed (9) near the AppImage (named only $APP, I don't use the .AppImage extension to made them more similar to a binary), any eventually generated "zs-old" or ".part" file will be removed (line 10):
 
    #!/bin/sh
    cd /opt/$APP
    mkdir tmp
    cd ./tmp
    wget $URL2.zsync;
    cd ..
    mv ./tmp/*mage.zsync ./$APP.zsync
    rmdir ./tmp
    zsync /opt/$APP/$APP.zsync
    rm -R -f /opt/$APP/*zs-old /opt/$APP/*.part
    chmod a+x /opt/$APP/$APP

#### Example4, appimageupdatetool to update AppImages (Audacity)
In this example we have our custom `appimageupdatetool` renamed `updater` that uses the `-O` option to update the program (line 3), this will generate eventually a *.part or *.zs-old file that will be removed at the end of the process (line 5), while the new one must be made executable (line 4).

    #!/bin/sh
    cd /opt/audacity
    ./updater -O ./audacity
    chmod a+x /opt/audacity/audacity
    rm -R -f /opt/audacity/*zs-old && rm -R -f /opt/audacity/*.part

# 7) Create the launcher (and the icon)
Now that we have the program in `/opt/$APP` and the link in `$PATH` (i.e. `/usr/local/bin`) we now need to run it.
For GUI applications, what we need is a simple launcher to be placed in `/usr/share/application` that allows us to run the program from the application menu.

A simple *.desktop file that use an icon placed in /opt/$APP looks like this:

    [Desktop Entry]
    Name=$APP
    Exec=$APP
    Comment=
    Icon=/opt/$APP/$APP.png
    Type=Application
    Categories=Utility;

If you want that your icon changes the theme, it must be placed in `/usr/share/pixmaps`, and the launcher will look like this:

    [Desktop Entry]
    Name=$APP
    Exec=$APP
    Comment=
    Icon=$APP
    Type=Application
    Categories=Utility;

You can place the icon wherever you want, the most important thing is that it must be listed in the /opt/$APP/remove script (see STEP 2).

If you have the original launcher of the application, remember to edit it the way it cannot go in conflict with any existing installation of the same software.

To place the launcher into the script, replace the word "LAUNCHER" with the content of the .desktop file you want to create:

    echo "LAUNCHER" >> /usr/share/applications/$APP.desktop

Optionally, if you've not placed a command before (for example in the STEP 4 during the compiling of a program), wou can download the icon in /opt/$APP this way:

    wget https://SITE/TO/THE/ICON.png -O /opt/$APP/$APP.png

# 8) Permissions
Finally, to use the `-u` option without root privileges and without the `sudo` command, give the right privileges to the current user:

    currentuser=$(who | awk '{print $1}')
    chown -R $currentuser /opt/$APP

Now you can do whatever you want in that directory.

# 9) Add a message
This part is basically useless since I entered the `am -a $PROGRAM` command at the end of each installation (option that shows anything you need to know about the program, including links). If you want, replace the word "MESSAGE" here...

    echo '

    MESSAGE 

    '

...with something like this...

    '

     "AM" Application Manager is provide by Ivan Alex HC

    SITE: https://github.com/ivan-hc/AM-application-manager 

    '

# Conclusions 
I know I haven't written the most comprehensive and technical guide one would expect from a developer, but I'm not a true developer, I'm just an amateur. I wrote "AM" just for fun, but I'm not a programming expert. I wrote this guide with the intention of helping those with limited programming knowledge, like me (at least one year ago), in a language that can be as simple and elementary as possible.

I hope you enjoyed the reading, my project and anything I'm trying to do for the community.

I hope you enjoy and join the "AM" project. :smile: 