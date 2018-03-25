https://flatpak.org/

## Getting runtime.

```
flatpak remote-add --from gnome-nightly https://sdk.gnome.org/gnome-nightly.flatpakrepo
flatpak install gnome-nightly org.gnome.Sdk
```

### debug symbols

If you want Debug symbols (1,1Gb)

```
flatpak install gnome-nightly org.gnome.Sdk.Debug
```

### Update runtimes

From time to time runtime is updated

```
flatpak update org.gnome.Sdk
```

### Broken builds on nightly

See on nigthly thinks can get broken. Check last time it was compiled in http://sdkbuilder.gnome.org/logs/ or https://build.gnome.org. Look for `build-gnome-sdk-images-master-x86_64.txt`

## Compiling: (out of tree)

```
flatpak build-init builder org.gnome.Builder org.gnome.Sdk org.gnome.Platform master
flatpak-builder --force-clean builder build-aux/flatpak/org.gnome.Builder.json --stop-at gnome-builder
```

For out of tree builds

### Autotools

```
mkdir build-autotools
cd build-autotools
flatpak build ../builder ../autogen.sh --prefix=/app --enable-tracing --enable-debug --with-channel=flatpak-nightly
flatpak build ../builder make CFLAGS="-ggdb3 -O0"
flatpak build ../builder make install
cd ..
```

### Meson

```
mkdir build-meson
cd build-meson
```
- debug optimized

```
flatpak build --env=CFLAGS='-lm' ../builder meson -Dglobal_c_args="['-ggdb3', '-O0']" --prefix=/app --libdir=/app/lib --buildtype=debugoptimized -Denable_tracing=true -Dwith_help=true -Denable_debug=true -Dwith_introspection=true -Dwith_vapi=true -Dwith_docs=true -Dwith_channel=flatpak-nightly ..
```

- full debug

```
flatpak build --env=CFLAGS='-lm -O0 -ggdb3' ../builder meson --prefix=/app --libdir=/app/lib --buildtype=plain -Denable_tracing=true -Dwith_help=true -Denable_debug=true -Dwith_introspection=true -Dwith_vapi=true -Dwith_docs=true -Dwith_channel=flatpak-nightly ..
```

```
flatpak build ../builder ninja
flatpak build ../builder ninja install
cd ..
```

## Installing 

```
flatpak build-finish --require-version=0.8.0 --allow=devel --talk-name=org.freedesktop.Flatpak --share=ipc --socket=x11 --socket=wayland --filesystem=home --filesystem=host --share=network --talk-name=org.gtk.vfs.* --system-talk-name=org.freedesktop.PolicyKit1 --system-talk-name=org.gnome.Sysprof2 --talk-name=org.gnome.CodeAssist.v1.* --filesystem=xdg-run/dconf --filesystem=~/.config/dconf:ro --talk-name=ca.desrt.dconf --env=DCONF_USER_CONFIG_DIR=.config/dconf --talk-name=org.freedesktop.FileManager1 --talk-name=org.gnome.SettingsDaemon.Color --talk-name=org.freedesktop.PackageKit --talk-name=org.freedesktop.secrets --filesystem=xdg-run/keyring --env=SSL_CERT_DIR=/etc/ssl/certs --filesystem=/etc/ssl:ro --filesystem=/etc/pki:ro --filesystem=/etc/ca-certificates:ro --filesystem=~/.local/share/flatpak --filesystem=/var/lib/flatpak builder
```

## Compile with vim

### Autotools
```
vim
:set makeprg=flatpak\ build\ builder\ make
:make
```

### Meson
```
vim
:set makeprg=flatpak\ build\ builder\ ninja
:make
```

That way you can navigate to warnings and errors

## Executing:

    flatpak-builder --run builder build-aux/flatpak/org.gnome.Builder.json gnome-builder -vvvv

## debugging:

    flatpak-builder --run builder build-aux/flatpak/org.gnome.Builder.json /bin/bash
    gdb --args gnome-builder -vvvv

## Updating official flatpak package:

```
flatpak build-export repo builder
flatpak remote-add --no-gpg-verify --if-not-exists builder-repo repo
flatpak install builder-repo org.gnome.Builder
```

## Building from Builder

If you run from builder you could want to enter into flatpak from command line. Here for a supposed hello-world app (change as necessary):

    $ flatpak-builder --run ~/.cache/gnome-builder/flatpak/staging/hello-world/flatpak\:org.gnome.Sdk-x86_64-master org.gnome.HelloWorld.flatpak.json /bin/bash

