# Asciiville Wiki

<div align="center"><p>
  <img src="pics/asciiville.png" style="width:800px;height:140px;">
</p></div>

Welcome to Asciiville!

The [Asciiville](https://github.com/doctorfree/Asciiville#readme)
project integrates and extends ASCII art, ASCII animations, and several
ASCII utilities to provide a lightweight, rich, powerful, and flexible
character based environment for Linux platforms.

## Table of contents

1. [Articles](#articles)
    1. [ASCII Art History](Ascii-Art-History)
    1. [Adding and Viewing Art Galleries](Adding-Art-Galleries)
    1. [ASCII Art Tools](Tools-Ascii-Art)
1. [Overview](#overview)
1. [Asciiville Commands](#asciiville-commands)
1. [Man Pages](#man-pages)
1. [Videos](#videos)
1. [Screenshots](#screenshots)
1. [Companion repositories](#companion-repositories)
1. [See Also](#see-also)

## Articles

### ASCII Art History

[ASCII Art History](Ascii-Art-History) provides us with a brief history
of the development of text based art over the millenia, concrete poetry to
typewriter art to ASCII and ANSI art.

### Adding and Viewing Art Galleries

[Adding and Viewing Art Galleries](Adding-Art-Galleries) details a brief
tutorial introduction to generating a new ASCII Art gallery and viewing it.

### ASCII Art Tools

[ASCII Art Tools](Tools-Ascii-Art) describes several tools not included in
Asciiville that may be of use in drawing and painting ASCII Art

## Overview

Asciiville provides several commands to manage and augment a Linux
console environment. The `asciiville` command acts as the primary
user interface and front-end for a variety of terminal commands,
`tmux` sessions, ASCII art displays, ASCII animations, and launching
character based utilities. The `asciiville` command can be used to launch:

* The lightweight character based system monitor, `btop`
* The lightweight character based web browser, `lynx` or `w3m`
* The lightweight character based mail client, `mutt`
* The lightweight character based FTP client, `cbftp`
* The lightweight character based music player, `mpcplus`
* The lightweight character based file manager, `ranger`
* The lightweight character based disk usage analyzer, `gdu`
* One or more terminal emulators running a command
* A tmux session
* A command line web search
* A zoomable map of the world
* A command line character based Twitter client
* A network download/upload speed test
* The AAlib BB demo running in a tmux session (Debian based systems only)
* Character based ASCII art and image to ascii conversion utility `jp2a`
* Display system info
* Display the Phase of the Moon
* Display a weather report
* Display the MusicPlayerPlus or RoonCommandLine interactive menus
* Any character based client the user wishes to run
* One of several ASCIImatics animations optionally accompanied by audio

Integration is provided for:

* [btop](https://github.com/doctorfree/Asciiville/btop/README.md), character based system monitor
* [cbftp](https://github.com/doctorfree/Asciiville/cbftp/README), character based FTP client
* [ddgr](https://github.com/doctorfree/Asciiville/ddgr/README.md), command line web search
* [lynx](https://lynx.invisible-island.net/), character based web browser
* [w3m](http://w3m.sourceforge.net/), another character based web browser
* [mutt](http://www.mutt.org/), character based email client
* [ranger](https://ranger.github.io/), character based file manager
* [gdu](https://github.com/dundee/gdu#readme), character based disk usage analyzer
* [mpcplus](https://github.com/doctorfree/MusicPlayerPlus/blob/master/mpcplus/README.md), featureful ncurses based Music Player client
* [mplayer](http://mplayerhq.hu/design7/info.html), a media player
* [asciimatics](https://github.com/peterbrittain/asciimatics) - automatically display a variety of character based animation effects
* [asciinema](https://asciinema.org/) - automatically create ascii character based video clips
* [rainbowstream](https://github.com/orakaro/rainbowstream) - command line character based Twitter client
    * See [the rainbowstream usage manual](https://rainbowstream.readthedocs.io/en/latest/#usage) to get started
* [mapscii](https://github.com/rastapasta/mapscii#readme), zoomable map of the world
* [tmux](https://github.com/tmux/tmux/wiki), a terminal multiplexer
* [wttr.in](https://github.com/chubin/wttr.in), console-oriented weather report
* Enhanced key bindings for extended control of terminal windows
* Several terminal emulators
    * xfce4-terminal
    * gnome-terminal
    * tilix
    * cool-retro-term
* [MusicPlayerPlus](https://github.com/doctorfree/MusicPlayerPlus#readme), character based suite of commands to manage music server and player
* [RoonCommandLine](https://github.com/doctorfree/RoonCommandLine#readme), command line control of the Roon audio system over a local network

## Asciiville Commands

Asciiville adds the following commands to your system:

* **asciiville** : primary user interface, invokes terminal emulators, ascii animations, system monitor, mail client, file manager, web browser, and more
* **btop** : character based system monitor
* **cbftp** : character based FTP client
* **ascinit** : one-time initializaton of a user's Asciiville configuration
* **btop-tmux** : runs btop in a tmux session
* **bb-tmux** : runs aalib bb demo in a tmux session
* **asciisplash** : fun ascii art screens using ASCIImatics animations. Ascii art commands:
    * **asciiart** : ASCIImatics animated art images
    * **asciijulia** : ASCIImatics animated zoom on a Julia Set
    * **asciiplasma** : ASCIImatics animated plasma graphic
    * **asciimpplus** : ASCIImatics animated Music Player Plus splash screen
* **chktermcolor** : checks if a terminal has 24-bit true color support
* **ddgr** : command line web search
* **jp2a** : image to ascii conversion utility
* **mapscii** : character based zoomable map of the world
* **rainbowstream** : command line Twitter client
* **set_xfce_trans** : sets an xfce4-terminal window's transparency level

Two companion repositories that may be of interest to Linux command line users
are the [MusicPlayerPlus project](https://github.com/doctorfree/MusicPlayerPlus)
and the [RoonCommandLine project](https://gitlab.com/doctorfree/RoonCommandLine).

The MusicPlayerPlus project provides integration and extension of several
character based audio packages designed to stream and play music. The project
includes the `mpcplus` character based Music Player Daemon (MPD) client as
well as several commands to provide a powerful and flexible command line
driven audio command environment.

The RoonCommandLine project provides Bash and Python scripts to enable
command line control of the Roon audio system over a local network using
the Python Roon API.

## Man Pages

- [asciiville(1)](asciiville.1) : primary user interface, front-end for all components
- [asciiart(1)](asciiart.1) : ASCIImatics animation featuring Asciiville features
- [asciijulia(1)](asciijulia.1) : ASCIImatics animation featuring a Julia Set
- [asciimpplus(1)](asciimpplus.1) : ASCIImatics animation featuring MusicPlayerPlus features
- [asciiplasma(1)](asciiplasma.1) : ASCIImatics animation featuring Plasma effect
- [asciisplash-tmux(1)](asciisplash-tmux.1) : ASCIImatics animations in Tmux front-end
- [asciisplash(1)](asciisplash.1) : ASCIImatics animations front-end
- [ascinit(1)](ascinit.1) : initialize the Asciiville environment
- [btop(1)](btop.1) : character based system monitor
- [cbftp(1)](cbftp.1) : character based FTP client
- [diagon(1)](diagon.1) : generate Ascii Art diagrams
- [show_ascii_art(1)](show_ascii_art.1) : ASCII art generation and display
- [show_moon(1)](show_moon.1) : display the phase of the Moon
- [show_weather(1)](show_weather.1) : display a weather report
- [termprofset(1)](termprofset.1) : manipulate terminal profiles and font sizes

## Videos

Introduction to Asciiville Video:
[![Asciiville Introduction](https://i.imgur.com/k7ZgRi4.png)](https://www.youtube.com/watch?v=t5bfVqqDvI0 "Asciiville Introduction")

Asciiville Art Slideshow Video:
[![Asciiville Art Slideshow](https://i.imgur.com/fZK70ZW.png)](https://www.youtube.com/watch?v=HQPvfJGo4VA "Asciiville Art Slideshow")

Asciiville Space Slideshow Video:
[![Asciiville Space Slideshow](https://i.imgur.com/TJomRY2.png)](https://www.youtube.com/watch?v=DZV69SYLvc4 "Asciiville Space Slideshow")

## Screenshots

<p float="left">
Asciiville Main Menu<br/>
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-Welcome.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-MainMenu.png" style="width:800px;height:600px;">
</p>
<p float="left">
Asciiville Sub-Menus: Ascii Art, Asciimatics Animations, MusicPlayerPlus, and RoonCommandLine<br/>
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-Art.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-Animation.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-Music.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Asciiville-Roon.png" style="width:800px;height:600px;">
</p>
<p float="left">
Ascii System Monitor, Maps, and Weather<br/>
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Btop.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Mapscii-Ukraine.png" style="width:800px;height:600px;">
  <img src="https://github.com/doctorfree/Asciiville/raw/main/screenshots/Weather.png" style="width:800px;height:600px;">
</p>

## Companion repositories

- [MusicPlayerPlus](https://github.com/doctorfree/MusicPlayerPlus)
- [MirrorCommand](https://gitlab.com/doctorfree/MirrorCommand)
- [MirrorImages](https://gitlab.com/doctorfree/MirrorImages)
- [DoctorFreeScripts](https://gitlab.com/doctorfree/DoctorFreeScripts)
- [RoonCommandLine](https://gitlab.com/doctorfree/RoonCommandLine)
- [MMM-YouTubeWebView Module](https://gitlab.com/doctorfree/MMM-YouTubeWebView)
- [MMM-TelegramCommands Module](https://gitlab.com/doctorfree/MMM-TelegramCommands)
- [MMM-MacAddressScan Module](https://gitlab.com/doctorfree/MMM-MacAddressScan)
- [MMM-InstagramView Module](https://gitlab.com/doctorfree/MMM-InstagramView)
- [core-custom-local Debian package](https://gitlab.com/doctorfree/core-custom-local)

## See Also

Asciiville includes a plethora of Ascii art, animation, utilities, and tools
but there are many more useful or fun character based projects you may wish
to install. Here are a few used by the Ascii Artists at Asciiville but not
included in the Asciiville project:

- [arttime](https://github.com/reportaman/arttime), curated text-art alarm/timer/notifications
- [ascii-image-converter](https://github.com/TheZoraiz/ascii-image-converter), converts digital images to ascii art
- [aview](http://aa-project.sourceforge.net/aview/), ASCII art image viewer: `sudo apt install aview`; `asciiview image.png`
- [bat](https://github.com/sharkdp/bat), a `cat` clone with syntax highlighting and `git` integration
- `cmatrix` : `sudo apt install cmatrix`; `cmatrix -a -b`
- `curl parrot.live` : watch a parrot groove
- `telnet towel.blinkenlights.nl` : watch 'Star Wars' in ASCII text in your terminal:
- `libaa-bin` : `sudo apt install libaa-bin`
    - aafire, aainfo, aasavefont, and aatest programs
    - demonstrate the capabilities of the aalib library
    - `aafire` displays burning ASCII art flames
    - `aainfo` displays info about the drivers and parameters aalib will use
    - `aasavefont` saves a font to a file
    - `aatest` tests the capabilities of aalib
- `caca-utils` : `apt-get install caca-utils`
    - cacaclock
    - cacademo
    - cacafire
    - cacaplay
    - cacaserver
    - cacaview
    - img2txt
- [lsd](https://github.com/Peltoche/lsd) : a rewrite of `ls` with added features like colors, icons, tree-view, more formatting options etc.
- [Moebius](https://github.com/blocktronics/moebius) : Photoshop-like ANSI Editor for MacOS, Linux and Windows
- [nerd-fonts](https://github.com/ryanoasis/nerd-fonts) : add a high number of extra glyphs from popular 'iconic fonts' such as Font Awesome, Devicons, Octicons, and others
