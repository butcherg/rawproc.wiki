Building rawproc is a bit challenging.  It uses a set of libraries that can be hard to de-conflict in your operating system.  I've recently simplified things somewhat by consolidating the gimage library into the rawproc source tree, but that created some new challenges.  One thing is probable; after successfully compiling rawproc, you'll probably have learned something new about how your operating system organizes libraries.

I'll describe the Linux and Windows situations separately.  As of 0.6.2, the autoconf configure script is capable enough to handle both environments.

# Prerequisites
rawproc requires the following libraries:
* JPEG: libjpeg, 6b or better.  TurboJPEG will also work.
* TIFF: libtiff, 4.0.6 or better.
* PNG: libpng, right now 1.6.34 is tested, but earlier will probably work.  How much earlier is up to speculation...
* wxWidgets: 3.1 is required, rawproc depends on some of its file handling routines.
* LittleCMS2: liblcms2, 2.8 works,but 2.9 is now available
* LibRaw: libraw, most rawproc development was done with 0.17, but 0.18.6 is now available.  If you want to keep up with new cameras, you'll need to set up to compile this one regularly.

# Linux
First, its significant to note that most Linux flavors have some version of libjpeg, libtiff, and libpng that will probably work.  Further, wxWidgets also depends on these three libraries, so it's probably easiest to just use the OS libraries for both wxwidgets and rawproc.  You'll probably need to install the -dev packages to make the header files available.  The problem child will likely be libpng, as its API has changed with almost every major release, and some OSs don't use the latest version (Ubuntu 16.04, for instance, uses version 1.2, which rawproc's PNG reader/writer isn't programmed for)

Second, it's probably most straightforward to compile wxWidgets.  You can attempt to install it with your OS's packages, but it's not likely to be version 3.1.  wxWidgets has a configure script, wx-config, that rawproc recognizes, and you don't even have to make install wxWidgets to use it. Also, note that GTK2 has been tested to work and GTK3 has been tested to not work, so make sure wxWidgets is going to link to GTK2 when you compile it.

Third, it's probably best to statically link LittleCMS and Libraw.  You can let them install into /usr/local, but rawproc has --with-switches to specify the include directory and .a file wherever they may reside.

Here's the steps I used to make rawproc on Ubuntu 17:
1. Make sure the JPEG, TIFF, and PNG libraries and headers are installed where gcc can find them.  If PNG is an old version, you can get the source from http://www.libpng.org/pub/png/libpng.html, compile it with --prefix=/usr/local, install, and run ldconfig to make sure the OS can find the .so file.

2. Compile wxWidgets:
* Get the source from http://wxwidgets.org/downloads/, unpack in a directory you can refer to later in the rawproc configure.
* Make a build-linux directory under the top level wxWidgets directory, cd into it
* ../configure with appropriate switches.  Here's my ../configure:

` ../configure --disable-shared --enable-unicode`

* Inspect the configure output, insure the JPEG, TIFF, and PNG libraries are system-provided, not built-in.  Also make sure GTK2 was found.
* Run make.  The result will be a bunch of .a static library files in lib/.
* In your build-linux directory, note the presence of the wx-config script. You'll need that when you compile rawproc.

3. Compile LittleCMS2:
* Get the source from http://www.littlecms.com/download.html, unpack in a directory you can refer to later in the rawproc configure.
* Make a build-linux directory under the top level lcms2 directory, cd into it.
* ../configure with appropriate switches.  Here's my ../configure:

`../configure --prefix=/usr/local --disable-shared`

* run make, then sudo make install.  The headers and .a files will be installed in /usr/local/include and /usr/local/lib, respectively.

4. Compile LibRaw:
* Get the sources from https://www.libraw.org/download.  Get both the Libraw-0.18.x.tar.gz and the Libraw-demosaic packs.
* Unpack Libraw in a directory you can refer to later in the rawproc configure.
* Unpack the GPL2 and GPL3 demosaic packs in the Libraw top directory.  That way, the Libraw configure script will find them automatically.
* Make a build-linux directory under the top level Libraw directory, cd into it.
* ../configure with appropriate switches.  Here's my ../configure:

`../configure --prefix=/usr/local --disable-shared --enable-openmp --enable-jpeg --enable-lcms --disable-examples`

* run make, then sudo make install.  The headers and .a files will be installed in /usr/local/include and /usr/local/lib, respectively.

5. And now, rawproc:
* Get the sources from https://github.com/butcherg/rawproc, either a .zip or .tar.gz to unpack, or clone the git repository.
* Make a build-linux directory under the top level rawproc directory, cd into it.
* ../configure with appropriate switches.  Here's my ../configure:

`../configure --enable-openmp --enable-optimization --with-wx-config=/home/glenn/ImageStuff/wxWidgets-3.1.0/build-gtk2/wx-config --with-lcms2-lib=/usr/local/lib/liblcms2.a --with-libraw-lib=/usr/local/lib/libraw_r.a`

A few of the switches beg explanation:
* --with-wx-config= provides the path to the wx-config script for the wxWidgets you just built.  It'll be used to generate LDFLAGS and CPPFLAGS parameters to use the wxWidgets libraries.
* --with-lcms2-lib= and --with-libraw-lib= provide the paths to the .a static libraries located in /usr/local/lib.  Note the libraw_r.a, that's the thread-safe version.  For the header files, gcc is probably configured to have /usr/local/include in its search path; if not, rawproc's configure has --with-*-include switches to point to them.

* Run make, then make makedoc.  This will provide rawproc and img executables, as well as the rawprocdoc.zip help file.  
* Copy the rawproc.conf file from the source code directory to either the directory with the rawproc executable, or to ~/.rawproc/.  You can customize the configuration parameters in rawproc at the Edit->Properties menu selection.


# Windows

(Under construction...)

