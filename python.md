## Installing Vim with Python 2.7 support

### Requirements & Version Checking

Python 2 with version >= 2.7 is required, check with the following command.
``` python --version ```

Also required is vim with +python support. This can be checked with the command
``` vim --version | grep +python ```
Alternatively, read the output of `:version` from within vim.

If you don't have the requirements see below.

### Ubuntu
If your distribution of Ubuntu comes with python 2.7 (like most recent), the packaged vim should be all that is needed. If it isn't installed then run:
```
sudo apt-get install vim
```

If you are on an older Ubuntu machine with 2.6 or older, see compiling instructions below to get latest python and/or vim compiled. Alternatively, you can try to find a PPA with 2.7, but I can't recommend one.

### Compiling From Source On POSIX
The following BASH script will do it for you. Though 

### Windows

#### GVim
On Windows, the tux project provides an up to date GVim with support for many interpreters including +python & +lua. Download and extract relevant version: [32 bit](http://tuxproject.de/projects/vim/complete-x86.7z) [64 bit](http://tuxproject.de/projects/vim/complete.7z) [build info](http://tuxproject.de/projects/vim/)
Ensure when you later pick installers for the interpreters they match the architecture here, as with your machine. So if you are 32 bit, don't pick anything but 32 bit installers.

Python support, I suggest ActiveState Python 2.7.x. [Download Page](http://www.activestate.com/activepython/downloads)

#### [msys2](http://sourceforge.net/projects/msys2/)

```sh
pacman -S python vim
```

