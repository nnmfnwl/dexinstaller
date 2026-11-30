### Example of setting up Simplex-Privacy-Messenger app in very secure, isolated way, running behind tor and ability to run multiple simplex accounts at once on Linux with dexsetup:
  * everything downloaded and configured by below example is very standard system packages installation/configuration or pure user-space-files thing in very isolated environment by firejail and tor by proxychains.

#### Downloading Installer itself (one time step, but could be repeated)
  * installer is simple script that takes care about installing or updating existing packages.
  * using tor and sandbox isolation
  * you can copy and paste all commands to download or update existing installer
```
# selecting dependency packages for secure network and system isolation
pkgs="proxychains4 tor torsocks wget";

# checking user tor access
groups | grep debian-tor > /dev/null && cfg_user_tor="echo 'Tor for ${USER} is already configured'" || cfg_user_tor="usermod -a -G debian-tor ${USER}";

# detecting administration access by sudo or su 
sudo -v; (test $? != 0) && su_cmd="echo 'Please enter ROOT password'; su - -c" || su_cmd="echo 'Please enter ${USER} sudo password'; sudo sh -c";

# standard operating system packages update
eval "${su_cmd} \"apt -y update; apt -y full-upgrade; apt -y install ${pkgs}; ${cfg_user_tor}; exit\""

# download and verification of installer itself
branch="main" && mkdir -p ~/dexsetup && cd ~/dexsetup && rm -f installer.sh && rm -f installer.sha512 && proxychains4 wget "https://github.com/nnmfnwl/dexinstaller/raw/refs/heads/${branch}/installer.sh" && proxychains4 wget "https://github.com/nnmfnwl/dexinstaller/raw/refs/heads/${branch}/installer.sha512" && sha512sum installer.sh | grep `cat installer.sha512` && (echo "installer fingerprint verification success") || (sha512sum installer.sh; echo "installer fingerprint verification failed"; rm -f installer.sh)

```

#### Installing Simplex
```
cd ~/dexsetup && bash installer.sh DEFAULT-N c-y dexsetup-update-y simplex-y

```

#### Update existing Simplex installation or installing if not exist.
```
cd ~/dexsetup && bash installer.sh DEFAULT-N c-y dexsetup-update-y simplex-y simplex-update-y
```

#### Setting up multiple profiles
  * with dexsetup.framework you can setup any number of profiles just in second!
  * example how to setup profile named `johnsmith`
```
cd ~/dexsetup/dexsetup && ./setup.simplex.profile.sh johnsmith
```

#### Restore Simplex profile from old account into isolated account
  * If you been using Simplex app before the old profile files could be found at `~/.config/simplex/` and `~/.local/share/simplex/`
  * You can very easy restore your simplex profile to be used securely by dexsetup into account of `johnsmith` as:
```
cp -r ~/.config/simplex/* ~/dexsetup/simplex/latest/data/profile/johnsmith.config
cp -r ~/.local/share/simplex/* ~/dexsetup/simplex/latest/data/profile/johnsmith.config

```

#### Make link and put it on Desktop
  * To make a link for specific simplex profile on Desktop, click with right mouse button and choose make a link and move file on your Desktop or use command:
```
ln -s ~/dexsetup/simplex/latest/firejail.simplex.default.sh ~/Desktop/simplex.default.sh
ln -s ~/dexsetup/simplex/latest/firejail.simplex.johnsmith.sh ~/Desktop/simplex.johnsmith.sh
```

#### How to start specific Simplex profile
  * To start simplex profile just double click on profile at your `desktop` or at `~/dexsetup/simplex/latest` and choose run or run in terminal or use command like:
```
cd ~/dexsetup/simplex/latest/ && ./firejail.simplex.default.sh
```

#### Thanks for reading, feedback is welcome.
  * [Contact me](https://github.com/nnmfnwl/dexinstaller#8-contact-me)
