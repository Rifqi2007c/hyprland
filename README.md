# Preview
![alt text](https://github.com/Rifqi2007c/hyprland/blob/main/screenshot_09062026_222932.png)

# requirement

# archlinux
 - package installer
```
sudo pacman -S git hyprland waybar network-manager-applet swaync rofi pavucontrol imagemagick fish nwg-look kitty ttf-nerd-fonts-symbols ttf-0xproto-nerd libnotify starship python-pywal grim slurp noto-fonts-cjk hyprpolkitagent xdg-desktop-portal-hyprland awww cava vimix-cursors
```
- AUR helper
```
yay -S ttf-0xproto tela-circle-icon-theme-dracula catppuccin-gtk-theme-macchiato
```
- set fish as default zsh
```
sudo pacman -S thunar neovim htop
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
  - Widget: catppuccin-machiato-mauve-standard+default
  - default font: 0xProto Nerd Font Regular
  - color scheme: prefer dark
  - Icon: Tela Circle dracula dark
  - Cursor: Vimix Cursor - White

> must have when using hyprland
> check: https://wiki.hypr.land/Useful-Utilities/Must-have/
 
# extra
 - [custom firefox css made by me](https://github.com/Rifqi2007c/firefox-css)
```
git clone https://github.com/Rifqi2007c/firefox-css.git
```
