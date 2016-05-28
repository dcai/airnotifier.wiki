1. Install Homebrew:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
2. Install python, pip, mongodb, airnotifier
```
brew install mongodb
pip install --upgrade distribute
pip install --upgrade pip
brew linkapps
ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist
mkdir -p /tmp/airnotifier/files
cd ~
git clone git://github.com/dongsheng/airnotifier.git airnotifier
cd airnotifier
sudo pip install -r requirements.txt
cp airnotifier.conf-sample airnotifier.conf
# change pemdir to /tmp/airnotifier/files
python install.py
python airnotifier.py
```
3. The setup process is similar to the one explained for Ubuntu.

## Testing that it works
1. In the web interface, create an access keys for testing. Give it all permissions. It's not good behaviour but for testing it's ok.
2. Do some curl calls. Go to https://github.com/airnotifier/airnotifier/tree/master/test, open one of the curl test, modify it to match your installation. You have done your first API call. Well done!