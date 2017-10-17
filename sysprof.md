a recent version of sysprof is needed to have profiling execution

To build:

```
jhbuild shell
git clone https://git.gnome.org/browse/sysprof
cd sysprof
mkdir build
cd build
meson --prefix=$HOME/jhbuild/install -Dwith_sysprof=host ..
ninja
ninja install
```