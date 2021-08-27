### :octocat: Have you seen [some](https://github.com/owl4ce/dotfiles#octocat-hi-there-thanks-for-visiting-) of it?

> **My preferences.**  
> Some of these are already in the package manager.

| Components                     | Packages / Programs                                                                                    |
|--------------------------------|--------------------------------------------------------------------------------------------------------|
| **Audio Volume Control**       | `alsa-utils` `pavucontrol` (pulseaudio/pipewire)                                                       |
| **Brightness Handler**         | [`brightnessctl`](https://github.com/Hummer12007/brightnessctl)                                        |
| **Wallpaper Setter**           | `nitrogen`                                                                                             |
| **Power Manager**              | `xfce4-power-manager`                                                                                  |
| **Lockscreen**                 | `slimlock` (deprecated)                                                                                |
| **Session Auto-locker**        | [`xautolock`](https://wiki.archlinux.org/index.php/Session_lock#xautolock)                             |
| **Clipboard Manager**          | `parcellite` `xclip`                                                                                   |
| **Calendar Pop-up** <u>tint2</u> | [`gsimplecal`](https://github.com/dmedvinsky/gsimplecal)                                             |
| **Authentication Agent**       | `polkit-gnome` or [`lxpolkit/lxsession`](https://wiki.archlinux.org/index.php/Polkit)                |
| **Network Manager**            | (`NetworkManager` + [`networkmanager_dmenu`](https://github.com/firecat53/networkmanager-dmenu)) or (single [IWD](https://wiki.archlinux.org/title/Iwd)) |
| **QT Themer** <u>gtk2</u>      | [`qtstyleplugins`](https://github.com/qt/qtstyleplugins)                                               |
| **GTK+ Themer** <u>live reload</u> | `lxappearance` [`xsettingsd`](https://github.com/derat/xsettingsd) (very optional)                  |
| **Screenshot App**             | `scrot`                                                                                                |
| **Archive Manager**            | `file-roller` ^[see archive support](https://archlinux.org/packages/extra/x86_64/file-roller/)         |
| **Image Viewer**               | `viewnior`                                                                                             |
| **Music Player**               | [`spotify`](https://www.spotify.com/us/download/linux/) [`playerctl`](https://github.com/altdesktop/playerctl) |
| **Video Player**               | `mpv`                                                                                                  |
| **Graphics Editor**            | `gimp-2.10` `inkscape`                                                                                 |
| **Document Viewer**            | `zathura`                                                                                              |
| **CLI Music Player**           | `mpd` `mpc` [`ncmpcpp`](https://github.com/ncmpcpp/ncmpcpp)                                            |
| **CLI System Monitor**         | `htop`                                                                                                 |
| **CLI System Information**     | [`neofetch`](https://github.com/dylanaraps/neofetch) `w3m`                                             |
| **Network Information**        | `iproute2` [`wireless-tools`](https://github.com/HewlettPackard/wireless-tools)                        |
| **Core Utils** <u>required</u> | `bc` `bash` `coreutils` `ffmpeg` `findutils` `grep` `imagemagick` `procps-ng` `psmisc` `python` `sed` `xorg-xprop` `xorg-xwininfo` |

<h2></h2>

> Below in **bold** print are highly required/recommended because otherwise setup might be flawed.

| Directory and Files                   | Usability                                                 | Is Required?                                              |
| ------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `~/.color-toys/`                      | A collection of scripts for color testing in the TE.      | recommended, depending on your needs.                     |
| **`~/.config/`**                      |                                                           |                                                           |
| **`~/.config/dunst/`**                | Dunst notification daemon configuration files.            | **yes**.                                                  |
| `~/.config/geany/`                    | Geany basic-IDE configuration files.                      | recommended, depending on your needs.                     |
| `~/.config/GIMP/`                     | GIMP graphics editor configuration files.                 | recommended, depending on your needs.                     |
| **`~/.config/gtk-3.0/`**              | GTK-3.0 configuration file.                               | **yes**.                                                  |
| `~/.config/htop/`                     | Htop system monitoring configuration file.                | recommended, depending on your needs.                     |
| `~/.config/inkscape/`                 | Inkscape vector graphics editor configuration file.       | recommended, depending on your needs.                     |
| `~/.config/mpv/`                      | MPV video player configuration files.                     | recommended, depending on your needs.                     |
| `~/.config/neofetch/`                 | Neofetch system information configuration files.          | recommended, depending on your needs.                     |
| **`~/.config/networkmanager-dmenu/`** | networkmanager-dmenu configuration files.                 | **recommended**, depending on your needs.                 |
| **`~/.config/obmenu-generator/`**     | Openbox dynamic menu generator configuration files.       | **yes**.                                                  |
| **`~/.config/openbox/`**              | All Openbox configuration files and all related scripts.  | **yes**.                                                  |
| **`~/.config/parcellite/`**           | Parcellite clipboard manager configuration file.          | **recommended**, depending on your needs.                 |
| **`~/.config/rofi/`**                 | Rofi advanced application launcher configuration files.   | **yes**.                                                  |
| **`~/.config/termite/`**              | Termite terminal emulator configuration file.             | **yes**, depending on your default terminal.              |
| **`~/.config/Thunar/`**               | Thunar file manager (right-click) configuration files.    | **recommended**, depending on your default file manager.  |
| **`~/.config/tint2/`**                | Tint2 panel configuration files and executors.            | **yes**.                                                  |
| `~/.config/viewnior/`                 | Viewnior image viewer configuration files.                | recommended, depending on your needs.                     |
| **`~/.config/xfce4/`**                | Thunar file manager (sidebar) configuration files.        | **recommended**, depending on your default file manager.  |
| `~/.config/zathura/`                  | Zathura document viewer configuration file.               | recommended, depending on your needs.                     |
| **`~/.config/picom.conf`**            | Picom compositor configuration file.                      | **yes**.                                                  |
| **`~/.fonts/`**                       | A bunch of required fonts.                                | **yes**.                                                  |
| **`~/.icons/`**                       | Papirus-Custom and gladient icons pack.                   | **yes**.                                                  |
| **`~/.local/`**                       | networkmanager-dmenu (modded) and ncmpcpp app launcher.   | **yes**, depending on your default music player and needs.|
| **`~/.lyrics/`**                      | Ncmpcpp lyrics directory.                                 | **yes**, depending on your default music player.          |
| **`~/.mpd/`**                         | MPD music player configuration files.                     | **yes**, depending on your default music player.          |
| **`~/.ncmpcpp/`**                     | Ncmpcpp configuration files and all related scripts.      | **yes**, depending on your default music player.          |
| **`~/.oh-my-zsh/`**                   | oh-my-zsh framework themes.                               | **recommended**, depending on your needs.                 |
| **`~/.scripts/`**                     | All related scripts.                                      | **yes**.                                                   |
| **`~/.themes/`**                      | GTK+ and Openbox themes.                                  | **yes**.                                                  |
| **`~/.urxvt/`**                       | URxvt terminal emulator extensions.                       | **yes**, depending on your default terminal.              |
| **`~/.wallpaper/`**                   | A bunch of included wallpapers.                           | **yes**, depending on your needs.                         |
| **`~/.gtkrc-2.0`**                    | GTK-2.0 configuration file.                               | **yes**.                                                  |
| `~/.nanorc`                           | GNU nano text-editor configuration file.                  | recommended, depending on your needs.                     |
| **`~/.owl4ce_var`**                   | The heart of all scripts.                                 | **yes**.                                                  |
| **`~/.Xresources`**                   | URxvt terminal emulator configuration file.               | **yes**, depending on your default terminal.              |
| **`~/.xsettingsd`**                   | xsettingsd configuration file.                            | **recommended**, but actually optional.              |
| **`~/.zshrc`**                        | Zsh with oh-my-zsh framework configuration file.          | **recommended**, depending on your needs.                 |