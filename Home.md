## Intro

Gnome builder worflow is based on its own gnome git repos and bugzilla. Read more here:

https://wiki.gnome.org/Apps/Builder/Contribute

While that's agile and powerful, its hard to follow big changes reapplying patchs buried inside a bugzilla conversation. This repos provide a easier approach to follow debugger feature and been able to contribute, pull, test or resolve bugs.

Expect rebases and history rewritings as things evolve and patches are included upstream. (This is happened already https://git.gnome.org/browse/gnome-builder/commit/?h=wip/chergert/debugger)

## Building gnome-builder

gnome-builder depends on gnome bleeding edge modules, so compile and run it is hard on an existing distro. You should use:

* [[jhbuild]]
* [[flatpak]]

 [jhbuild](https://developer.gnome.org/jhbuild/) to create an up-to-date gnome environment ready to execute gnome-builder.

At this time this repo is focused on adding debugger feature to gnome-builder. To contribute:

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

5. Provide feedback, complete open issues or add new ones (bugs or feature request) 

## Learning GTK+, gtkmm, GObject and GLib

Great as it is based on a template and full of examples and screenshots
http://prognotes.net/2016/03/gtk-3-c-code-hello-world-tutorial-using-glade-3/


https://people.gnome.org/~swilmet/glib-gtk-book/
convert to html with htlatex mydocument.tex

https://developer.gnome.org/gtkmm-tutorial/stable/
Using templates from anjuta or builder implement it

https://developer.gnome.org/gtk3/stable/gtk-getting-started.html
Same for these examples

https://developer.gnome.org/gobject/stable/
gobject info and tutorial

https://www.ibm.com/developerworks/linux/tutorials/l-glib/
glib tutorial