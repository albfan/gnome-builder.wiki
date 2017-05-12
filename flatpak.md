https://flatpak.org/

## Getting runtime.

```
flatpak remote-add --from gnome-nightly https://sdk.gnome.org/gnome-nightly.flatpakrepo
flatpak install gnome-nightly org.gnome.Sdk
```

If you want Debug symbols (1,1Gb)

```
flatpak install gnome-nightly org.gnome.Sdk.Debug
```

## Compiling:

```
flatpak build-init builder org.gnome.Builder org.gnome.Sdk org.gnome.Platform master
flatpak-builder builder org.gnome.Builder.json --stop-at gnome-builder
flatpak build builder ./autogen.sh --prefix=/app --enable-tracing --enable-debug --with-channel=flatpak-nightly
flatpak build builder make CFLAGS="-ggdb3 -O0"
flatpak build builder make install
```

## Executing:

    flatpak-builder --run builder org.gnome.Builder.json gnome-builder -vvvv

## debugging:

    flatpak-builder --run builder org.gnome.Builder.json /bin/bash
    gdb --args gnome-builder -vvvv

## Updating official flatpak package:

```
flatpak build-export repo builder
flatpak remote-add --no-gpg-verify --if-not-exists builder-repo repo
flatpak install builder-repo org.gnome.Builder
```
