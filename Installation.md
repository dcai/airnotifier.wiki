## Debian 

(Credits to [Jerome Mouneyrac](https://github.com/mouneyrac))

### Install Python packages
```
sudo apt-get install python-pip python-dev build-essential
sudo easy_install -U pip # Optional: it's useful when you have some issue like "pkg_resources.DistributionNotFound: pip==1.1"
sudo pip install --upgrade pip
sudo pip install --upgrade virtualenv
sudo pip install tornado
sudo pip install pymongo
```

### Install MongoDB
```
sudo apt-get mongodb
```

### Create directories
```
sudo mkdir /var/airnotifier
sudo mkdir /var/airnotifier/files
```

### Git clone AirNotifier app
```
cd ~/MYSELF/
git clone git://github.com/dongsheng/airnotifier.git airnotifier
```

### Setup AirNotifier

Copy airnotifier.conf-sample to airnotifier.conf, and change the settings accorddingly.

Run the command below to set up the initial admin user:
```
python install.py
```

### Set up IPTables rules
```
vim /etc/iptables.up.rules
```
Add:
```
-A INPUT -p tcp -m state --state NEW,ESTABLISHED -s YOUR_SERVER_IP -d YOUR_SERVER_IP --dport 27017 -j ACCEPT
-A INPUT -p tcp -m state --state NEW --dport 8801 -j ACCEPT
```
```
sudo /sbin/iptables -F
sudo /sbin/iptables-restore < /etc/iptables.up.rules
```

### Start AirNotifier app
```
sudo python airnotifier.py >> airnotifier.log 2>> airnotifier.log &
```
Note: the server will start in the background (so the server doesn't get kill once the terminal is closed) . The log will be saved in airnotifier.log (you want a cron to clean it time to time as it's currently dev logging). To kill the process, run 'top' and kill the python job (hopefully you'll run only one python job).

Alternative to find the process running it:
```
ps -ef | grep python
```

### Try it out
In your browser: http://YOUR_SERVER_IP:8801