Welcome to the AM-application-manager wiki!

Here I will try to explain the [installation script](https://github.com/ivan-hc/AM-Application-Manager/tree/main/programs)'s workflow for a program to be better managed by "AM", trying to use a language that is as simple and elementary as possible.

# How an installation script works
Each script is written exclusively for "AM" (and is structured in such a way that even "[AppMan](https://github.com/ivan-hc/AppMan)", the non-root version of "AM", can modify it to manage programs locally).

We can divide the stages of an installation's process as follows:

1. Creating the main folder of the program in /opt, as already suggested by the [Linux Standard Base](https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/opt.html) (LSB);
2. Creating a script named "remove", needed to uninstall averything (this must be the first one to be created, in order to quickly resolve any aborted/brocken installations using the `-r` option);
3. Download and/or compile the program (this operation varies depending on how the program is distributed);
4. Creating a link in `$PATH` (usually `/usr/local/bin`, but also `/usr/bin`, `/usr/games` or `/usr/local/games`);
5. Creating a script named "AM-updater", which is a kind of "copy" of step "3" (see above) that may include options to recognize newer versions of the program. NOTE that if you intend to create a script for the fixed version of a program, you can also skip this step;
6. Create a launcher and download an icon. Note that if you intend to create a script for a command line utility, you can also skip this step;
7. Change the permissions in the program folder, so you can use the update function (step 5) without using "sudo" privileges.

The most difficult step to overcome is certainly the number "3", given the great variety of methods in which authors distribute their software, while all the other steps are much easier to overcome.

# How to download a template
Some "templates" are already available [here](https://github.com/ivan-hc/AM-Application-Manager/tree/main/templates) or by downloading them using the `-t` option, this way:

    am -t $PROGRAM

Where $PROGRAM is the name of the program you want to create a script for. The command will generate a script named $PROGRAM.AM (I wrote the availability of a ".AM" extension to prevent overwriting of files on your desktop with the same name of the script you want write, you can safelly remove it).

If you open the script, you can read some uppercased parts that you must replace manually (ICON, LAUNCHER, URL...).

# Index of this wiki
Keep reading to understand how each script works and how you can write one from scratch.

You can use the index here, on the side, to navigate all pages of this wiki.

* [Home](https://github.com/ivan-hc/AM-Application-Manager/wiki)
* [Step 1: create the main directory](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-1:-create-the-main-directory)
* [Step 2: create the "remove" script](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-2:-create-the-%22remove%22-script)
* [Step 3: download the program](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-3:-download-the-program)
* [Step 4: link to a $PATH](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-4:-link-to-a-$PATH)
* [Step 5: the "AM updater" script](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-5:-the-%22AM-updater%22-script)
* [Step 6: launchers and icons](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-6:-launchers-and-icons)
* [Step 7: permissions](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-7:-permissions)
* [Step 8 (optional): your signature](https://github.com/ivan-hc/AM-Application-Manager/wiki/Step-8-(optional):-your-signature)

Enjoy the reading!