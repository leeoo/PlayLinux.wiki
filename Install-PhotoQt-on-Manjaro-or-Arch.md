* Download source pakcage

[AUR - PhotoQt](https://aur.archlinux.org/packages/photoqt/)

* Install below depends in Octopi

depends=('exiv2' 'graphicsmagick' 'qt5-imageformats' 'qt5-multimedia')
makedepends=('cmake' 'qt5-tools')

* Make package
Extract photoqt-1.2.tar.gz, then execute following commands to make PhotoQt package in Bash.

```Bash
cd photoqt-1.2
makepkg
```

* Install PhotoQt
```Bash
sudo pacman -U photoqt-1.2-1-x86_64.pkg.tar.xz
```
