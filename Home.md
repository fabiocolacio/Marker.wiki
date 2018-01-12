Welcome to the Marker wiki!
## Installation Instructions

### Packages

 - [AUR Arch Linux](https://aur.archlinux.org/packages/marker-git/) (thanks to @mmetak)

### Installation From Source

Dependencies
 - meson >= 0.37.0 (install only)
 - gtk3-devel >= 3.20
 - gtksourceview3-devel
 - webkitgtk4-devel
 - gtkspell
 - pandoc

#### Build Instructions

Note: For a more stable experience, users are recommended download release tarball rather than cloning from master.

```bash
$ git clone https://github.com/fabiocolacio/Marker.git
$ cd Marker
$ mkdir build && cd build
$ meson ..
$ ninja
$ sudo ninja install
```