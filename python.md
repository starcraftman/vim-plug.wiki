## Installing Vim with Python 2.7 support

Work in progrss...

This is a page for details on getting vim-plug to support parallel installation with +python.

### Ubuntu
If the command `python --version` returns version >= 2.7, then it should work out of the box. Default vim in Ubuntu has +python support. If it isn't installed then run:
```
sudo apt-get install vim
```

If you are on an older Ubuntu machine with 2.6 or older, see compiling instructions.

### Windows

#### [msys2](http://sourceforge.net/projects/msys2/)

```sh
pacman -S ruby vim
```

#### GVim