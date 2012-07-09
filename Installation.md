## Debian 

(Credits to [Jerome Mouneyrac](https://github.com/mouneyrac))

### Install Python packages
```
sudo apt-get install python-pip python-dev build-essential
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
git clone git://github.com/dongsheng/airnotifier.git ./airnotifier
sudo python install.py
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
sudo python airnotifier.py

Note: to start the server in the background (so the server doesn't get kill once the terminal is closed) add '&' at the end of the command line. However you'll lose the log (I know you can redirect with >, but I didn't make it work yet). To kill the process, run 'top' and kill the python job (hopefully you'll run only one python job).
```

### Try it out
In your browser: http://YOUR_SERVER_IP:8801