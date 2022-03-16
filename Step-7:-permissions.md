Finally, to use the `-u` option without root privileges and without the `sudo` command, give the right privileges to the current user:

    currentuser=$(who | awk '{print $1}')
    chown -R $currentuser /opt/$APP

Now you can do whatever you want in that directory.