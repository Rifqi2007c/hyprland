# Preview
![alt text](https://github.com/Rifqi2007c/hyprland/blob/main/screenshot_09062026_222932.png)

# requirement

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
- cd into ~/.config/hypr/scripts and chmod +x everything
```
cd ~/.config/hypr/scripts
sudo chmod +x cava.sh gamemode.sh notify-send.sh powermenu.sh volume.sh wallselect.sh waybar.sh
sudo chmod +x player-notification/player-notification.sh
sudo chmod +x player-notification/player-notification-run.sh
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
