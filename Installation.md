## Install dependencies
Hyprland
```
hyprland xdg-desktop-portal-hyprland xorg-xwayland qt5-wayland qt6-wayland qt5ct qt6ct libva linux-headers 
```

If you use nvidia install also
```
libva-nvidia-driver-git
```

Pipewire
```
pipewire pipewire-alsa pipewire-pulse pipewire-jack pavucontrol wireplumber
```

Components
```
ignis dart-sass nm-connection-editor \
polkit-gnome swaylock-effects pamixer grimblast-git \
kitty thunar thunar-archive-plugin file-roller xdg-user-dirs \
python-requests python-jinja python-materialyoucolor python-pillow \
gst-plugin-pipewire gst-plugins-good gst-plugins-ugly networkmanager \
ttf-jetbrains-mono ttf-nerd-fonts-symbols papirus-icon-theme
```

## Clone repo and configs
```
git clone https://github.com/linkfrg/dotfiles.git --depth 1
cp -R dotfiles/.config/* ~/.config/
cp -R dotfiles/Material ~/.local/share/themes
```

## User dirs
```
LC_ALL=C xdg-user-dirs-update --force
```