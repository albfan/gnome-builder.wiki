Get into a flatpak shell

    $ flatpak-builder --run builder build-aux/flatpak/org.gnome.Builder.json /bin/bash

1. Create two fifos: 

    mkfifo fifo_stdin
    mkfifo fifo_stdout

In other flatpak shell, open stdout on background, and write to stdin: 

    cat fifo_stdout &
    cat > fifo_stdin

In your python code add: 

    import pdb
    mypdb=pdb.Pdb(stdin=open('fifo_stdin','r'), stdout=open('fifo_stdout','w'))
    mypdb.set_trace()

This lacks readline features, but is fully functional
 