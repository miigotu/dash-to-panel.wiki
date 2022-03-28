# Installation from GNOME Extensions

The easiest way to install the latest official version of Dash-to-Panel is from [GNOME Extensions](https://extensions.gnome.org/extension/1160/dash-to-panel/).

# Installation from Package Manager
After installing from one of the distribution-specific package managers below, a Shell reload (Alt+F2 r Enter) or logout is required, and the extension has to be enabled with gnome-tweak-tool or with dconf.

## Ubuntu
_This method is not currently recommended as the Ubuntu 20.04 package is pinned to an old version which is not compatible with the newer version of GNOME in their repo_
```
sudo apt-get install gnome-shell-extension-dash-to-panel
```
## Arch
Package available in [AUR](https://aur.archlinux.org/packages/gnome-shell-extension-dash-to-panel/)

# Installation from Github

The extension can be installed directly from source, either for the convenience of using git or to test the latest development version.

## General instructions

Clone the desired branch with git
<pre>git clone https://github.com/home-sweet-gnome/dash-to-panel.git</pre>
or download the branch from github. A simple Makefile is included. Then run
<pre>
make install
</pre>
to install the extension in your home directory. A Shell reload (<code>Alt+F2 r Enter</code>) or logout is required, and the extension has to be enabled  with *gnome-tweak-tool* or with *dconf*.

## Full installation scripts for development version
### Ubuntu 19.10+ (Xorg)

```
#!/bin/bash
#-- Create Temporary Folder ------------------------------------
declare folder_name="$RANDOM-dash-to-panel";
declare folder_path="/tmp/$folder_name"

mkdir "$folder_path";
cd "$folder_path";

#-- Download Source Code ------------------------------------
sudo apt install git -y;
git clone "https://github.com/home-sweet-gnome/dash-to-panel.git";
cd "dash-to-panel/";

#-- Install Dependencies  ------------------------------------
sudo apt install gettext -y;
sudo apt install make -y;

#-- Install Extension ------------------------------------
make install;
gnome-extensions enable "dash-to-panel@miigotu.github.com";
busctl --user call "org.gnome.Shell" "/org/gnome/Shell" "org.gnome.Shell" "Eval" "s" 'Meta.restart("Restarting…")';

#-- Remove Temporary Folder ------------------------------------
rm -rf "$folder_path";
```
