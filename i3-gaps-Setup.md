# Intro
I currently have a [Lenovo Thinkpad X1 Carbon Gen 6](https://wiki.archlinux.org/index.php/Lenovo_ThinkPad_X1_Carbon_(Gen_6)) and I wanted to document my process of getting i3-gaps working and setup on a fresh install of an Ubuntu-based distro.

I am currently using [Pop! OS](https://system76.com/pop) by System 76, but these instructions should work on any Ubuntu-based distro.

I am assuming you are using the i3 config in my dotfiles repo here: https://github.com/jwon/dotfiles/blob/master/i3/.config/i3/config

# HiDPI Support
The X1 Carbon has a HiDPI screen and that doesn't bode well with i3's initial setup. Everything looks tiny. 

Quick and easy fix can be found here: https://dougie.io/linux/hidpi-retina-i3wm/

Basically, there's two thing you need to do.
First, create/edit `~/.Xresources` and add the following:
```
Xft.dpi: 192
URxvt.font: xft:FiraMono-Regular:size=10
Xft.autohint: 0
Xft.lcdfilter:  lcddefault
Xft.hintstyle:  hintfull
Xft.hinting: 1
Xft.antialias: 1
Xft.rgba: rgb
```
Secondly, create/edit `~/.profile` and add the following:
```
export GDK_SCALE=2
export GDK_DPI_SCALE=0.5
export QT_AUTO_SCREEN_SCALE_FACTOR=1
```
Reboot and things should look much better.