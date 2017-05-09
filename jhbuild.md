 [jhbuild](https://developer.gnome.org/jhbuild/) 

To create an up-to-date gnome environment ready to execute gnome-builder.

1. check jhbuild install (install all required modules on distros outside debian and ubuntu, package names can differ: In my distro -arch linux- a required package xorg-macros is called xorg-util-macros, etc...)

        $ jhbuild sysdeps

2. config jhbuild to use this repo and debugger branch:

        $ echo "branches['gnome-builder'] = ('https://github.com/albfan/gnome-builder', 'debugger')" >> ~/.config/jhbuildrc
        $ echo "branches['nemiver'] = ('https://github.com/albfan/nemiver', 'master')" >> ~/.config/jhbuildrc

3. build

        $ jhbuild build nemiver #use buildone on next compilations
        $ jhbuild build gnome-builder #use buildone on next compilations
4. run

        $ jhbuild run gnome-builder
