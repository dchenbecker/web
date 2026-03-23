---
title: "Download"
menus:
  main:
    name: "Download"
    weight: 2
draft: false
---
Download
========

Download Frescobaldi
--------------------

#### Mac OS X

For Mac OS X [DMG disk
images](https://github.com/wbsoft/frescobaldi/releases) are provided,
containing an application bundle that you can drag and drop in your
Applications folder. 64 bit and 32 bit versions are provided (the
\"Frescobaldi-2.x.x-x86\_64.dmg\" and \"Frescobaldi-2.x.x-i386.dmg\"
files, respectively). As an alternative you can [install via Homebrew or
MacPorts](https://github.com/wbsoft/frescobaldi/wiki/How-to-install-Frescobaldi-on-Mac-OS-X)
([français](https://github.com/wbsoft/frescobaldi/wiki/Comment-installer-Frescobaldi-sous-Mac-OS-X),
[italiano](https://github.com/wbsoft/frescobaldi/wiki/Come-installare-Frescobaldi-in-Mac-OS-X)).

With either installation method, you might want to [enable MIDI playback
from within
Frescobaldi](https://github.com/wbsoft/frescobaldi/wiki/MIDI-playback-on-Mac-OS-X)
([français](https://github.com/wbsoft/frescobaldi/wiki/Playback-MIDI-sous-Mac-OS-X),
[italiano](https://github.com/wbsoft/frescobaldi/wiki/Riproduzione-MIDI-in-Mac-OS-X)).

Install a copy of [LilyPond](http://lilypond.org/) as well.

#### Windows

For MS Windows a [full
installer](https://github.com/wbsoft/frescobaldi/releases) is provided,
containing all components needed by Frescobaldi (the
\"Frescobaldi.Setup.x.y.z.exe\" file). It might be necessary to install
the [Visual C++ 2015 x86 runtime
module](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
from Microsoft.

It is recommended to uninstall an onder version first before installing
a new version of Frescobaldi.

And of course, install a copy of [LilyPond](http://lilypond.org/)!

#### Linux

Frescobaldi is packaged by most Linux distributions and can be easily
installed using a software center or the command line:
`sudo apt-get install frescobaldi` on Debian-based distros,
`sudo dnf install frescobaldi` on RPM-based distros.

Frescobaldi is available also as
[flatpak](https://flathub.org/apps/details/org.frescobaldi.Frescobaldi).
The Flatpak package bundles all the running dependencies as well as
LilyPond in both stable and development versions. It\'s the easiest way
to run Frescobaldi in the rare case it\'s not packaged by your distro.

In some cases (debug, testing new features) you might want to run
Frescobaldi from source, see below.

#### Installing from source

You can download Frescobaldi from the [GitHub project releases
page](https://github.com/wbsoft/frescobaldi/releases).

An installable Python module is provided (the
\"frescobaldi-x.y.z.tar.gz\" file). This can be used on all operating
systems. Unpack and then read the INSTALL file about installation
options.

**Frescobaldi 2** needs the [Python interpreter](http://www.python.org/)
version 2.7 or higher (3.2+ is also supported), the [PyQt4
library](http://www.riverbankcomputing.co.uk/) and the
[python-ly](https://pypi.python.org/pypi/python-ly) package. Optional
but strongly recommended are
[Python-Poppler-Qt4](https://github.com/wbsoft/python-poppler-qt4) for
viewing PDF documents and
[Python-PortMidi](http://portmedia.sourceforge.net/portmidi/) for MIDI
playback.

Installation order:

-   Install [Python 3.2 or higher or Python
    2.7](http://www.python.org/download/) (not 2.7.0)
-   Install
    [PyQt4](http://www.riverbankcomputing.co.uk/software/pyqt/download),
    using the same Python version of course.
-   Install [python-ly](https://pypi.python.org/pypi/python-ly)
-   Install Frescobaldi (will work, but without PDF and MIDI support)
-   Install
    [Python-Poppler-Qt](https://github.com/wbsoft/python-poppler-qt4)
-   Install
    [Python-PortMidi](http://portmedia.sourceforge.net/portmidi/). If
    this one is difficult to install, you can also use
    [Pygame](http://www.pygame.org/download.shtml), which too contains
    the Python-PortMidi library.

**Frescobaldi 3** needs [Python](http://www.python.org/) version 3.4+,
[PyQt5](http://www.riverbankcomputing.co.uk/) and
[Python-Poppler-Qt5](https://github.com/wbsoft/python-poppler-qt5). And
of course [python-ly](https://pypi.python.org/pypi/python-ly) and
[Python-PortMidi](http://portmedia.sourceforge.net/portmidi/), installed
for the same Python version.

Installation order:

-   Install [Python 3.6 or higher](http://www.python.org/download/)
-   Install
    [PyQt5](https://www.riverbankcomputing.com/software/pyqt/download5),
    using the same Python version of course.
-   Install [python-ly](https://pypi.python.org/pypi/python-ly)
-   Install Frescobaldi (will work, but without PDF and MIDI support)
-   Install
    [Python-Poppler-Qt5](https://github.com/wbsoft/python-poppler-qt5)
-   Install [qpageview](https://qpageview.org/) (for Frescobaldi \>=
    3.2)
-   Install
    [Python-PortMidi](http://portmedia.sourceforge.net/portmidi/). If
    this one is difficult to install, you can also use
    [Pygame](http://www.pygame.org/download.shtml), which too contains
    the Python-PortMidi library. Use the correct Python version!

For Linux, all dependencies can be installed via the package manager or
manually.

On the Links page, you can find links to [packaged releases of
Frescobaldi for specific operating system versions](links#distros).

### Frescobaldi 1:

You can download the sourcecode for Frescobaldi 1.x (the old stable
version for KDE4) from its [GoogleCode project
pages](http://code.google.com/p/lilykde/downloads/list?can=2&q=frescobaldi).
Frescobaldi 1 only works on platforms that have KDE4 available. Note
that you need not to *run* the KDE desktop environment: you can run any
desktop environment to use Frescobaldi, but you just need to install the
base libraries of KDE.
:::
