## Introduction
This is converted from CVS repository from [sourceforge.net](https://sourceforge.net/p/xxkb/).
While project from sourceforge looks like abandoned, this repository is collection useful patches from everywhere.

## Changes
* Some Debian package patches merged
* Add option `XXkb.keymask.cycle`. Usefull if you have more then two layouts. This added possibility to use hotkey for changing layouts in cycle. Otherwise you forced use mouse for this.

  For example, if you have `CapsLock` as layout switch adding this option make `Ctrl-CapsLock` cyclic chaining layouts.
`~/.xxkbrc`
```
   XXkb.keymask.cycle: ctrl
```
* Add [patch](https://sourceforge.net/p/xxkb/patches/3/) 'Add layout state output to another process' by [Vladimir Rudnyh](https://sourceforge.net/u/dreadatour/profile)
* Add [Estonian language flags](https://sourceforge.net/p/xxkb/feature-requests/6/) by [Dknight](https://sourceforge.net/u/dknight1/profile/)
* Add Poland language flags from Gentoo port