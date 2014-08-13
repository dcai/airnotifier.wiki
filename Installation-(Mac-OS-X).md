1. Install Homebrew:
```
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"
```
2. Install python, pip, mongodb, airnotifier
These are the command lines that I executed to install the all thing on my Mac. Change jerome by your Mac username. Obviously it's not the best way (twice running python install, probably unuseful pip upgrade, chown on /usr/local/lib), but I confirm it works in this order.
```
brew install python
sudo chown -R jerome /usr/local/lib
brew link sqlite
brew install mongodb
pip install --upgrade distribute
pip install --upgrade pip
brew linkapps
ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist
sudo mkdir /var/airnotifier
sudo mkdir /var/airnotifier/files
chown -R jerome /var/airnotifier/
cd ~/Applications/
git clone git://github.com/dongsheng/airnotifier.git airnotifier
cd airnotifier
sudo easy_install -U pip
sudo pip install -r requirements.txt
cp airnotifier.conf-sample airnotifier.conf
python install.py
python airnotifier.py
```

3. The setup process is similar to the one explained for Ubuntu.

## Testing that it works
1. In the web interface, create an access keys for testing. Give it all permissions. It's not good behaviour but for testing it's ok.
2. Do some curl calls. Go to https://github.com/airnotifier/airnotifier/tree/master/test, open one of the curl test, modify it to match your installation. You have done your first API call. Well done!