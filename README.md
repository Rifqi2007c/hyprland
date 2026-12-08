# Preview
![alt text](https://github.com/Rifqi2007c/hyprland/blob/main/screenshot_09062026_222932.png)

# requirement
- git
- hyprland
- waybar
- network-manager-applet
- swaync
- rofi
- pavucontrol
- imagemagick
- nwg-look
- kitty
- nerdfonts-symbol
- 0xProto-nerdfonts
- libnotify
- pywal16
- grim
- slurp
- hyprpolkitagent
- xdg-desktop-portal-hyprland
- awww

### optional
- cava
  - required for audio visualizer in waybar
  - can bump cpu usage by 1%


# clone the repo
```
git clone https://github.com/Rifqi2007c/hyprland.git
```
# manual setup
- cd into the repo
```
cd hyprland
```
- copy this repo .config to your home directory
```
cp -r .config ~
```
- chmod +x everything in ~/.config/hypr/scripts
```
cd ~/.config/hypr
sudo chmod -R +x scripts
```
## waybar pywal not work?
pywal will not work out of the box here a way to fix this
- generate pywal color for all the wallpapers first. for example...
```
wal -i ~/.config/hypr/wallpapers/phony.jpg -s
```
or using wallpaper switcher shortcut `SUPER+w`
### waybar pywal
- edit the waybar style.css
```
@import url('file:///home/rifqi/.cache/wal/colors-waybar.css');
```
change rifqi into your username

# changing theme/icon/cursor
- use GTK Settings(nwg-look)
  - default font: 0xProto Nerd Font Regular
  - color scheme: prefer dark
  - cursor: vimix-curosr white

> must have when using hyprland
> check: https://wiki.hypr.land/Useful-Utilities/Must-have/
 
# extra
 - [custom firefox css made by me](https://github.com/Rifqi2007c/firefox-css)
 - [rifqi-fasfetch](https://github.com/Rifqi2007c/rifqi-fastfetch)
