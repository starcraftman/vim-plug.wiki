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
The following shell script should build python/vim assuming requirements are met, just change the apt-get line to whatever your package manager uses. Edit DIR to  change where python & vim will be installed to. 

IMPORTANT: To use these daily, make sure your `.bashrc` or other init file updates PATH so that $DIR/bin is on it. So for BASH, in your `.bashrc` append `export PATH=/usr/local/bin:$PATH`.

```sh
#!/usr/bin/env bash
PYTHON_URL=https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tar.xz                                                                
JOBS=1
if [ -e /proc/cpuinfo ]; then
    JOBS=$(cat /proc/cpuinfo | grep processor | wc -l)
fi
# This is where python & vim will be installed to
DIR=/usr/local
# Favor new builds over packages
export PATH=$DIR/bin:$PATH

# List of dependencies on Ubuntu
sudo apt-get install build-essential autoconf libncurses5-dev xz-utils curl mercurial

# Build python 2.7, install to $DIR
PYARC=python.tar.xz
curl -fLo $PYARC $PYTHON_URL
xzcat $PYARC | tar xvf -
cd Python*
./configure --prefix=$DIR
make -j $JOBS
sudo make install
cd -
\rm -rf Python* $PYARC

# Build vim with +python, install to $DIR
hg clone https://code.google.com/p/vim/
cd vim
./configure --with-features=huge --enable-pythoninterp \
--with-python-config-dir=$DIR/lib/python2.7/config --prefix=$DIR
make -j $JOBS
sudo make install
cd -      
\rm -rf vim
```
 
### Windows

#### GVim
On Windows, the tux project provides an up to date GVim with support for many interpreters including +python & +lua. Download and extract relevant version: [32 bit](http://tuxproject.de/projects/vim/complete-x86.7z) [64 bit](http://tuxproject.de/projects/vim/complete.7z) [build info](http://tuxproject.de/projects/vim/)
Ensure when you pick interpreter installers that match the architecture here, as with your machine. So if you are 32 bit, don't pick anything but 32 bit installers.

Python support, I suggest ActiveState Python 2.7.x. [Download Page](http://www.activestate.com/activepython/downloads)

#### [msys2](http://sourceforge.net/projects/msys2/)
Untested, assumed based on ruby page.

```sh
pacman -S python vim
```

