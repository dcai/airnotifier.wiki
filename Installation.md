## Debian 

(Credits to [Jerome Mouneyrac](https://github.com/mouneyrac))

### Install Python packages
```
sudo apt-get install python-pip python-dev build-essential
sudo easy_install -U pip
sudo pip install --upgrade pip
sudo pip install --upgrade virtualenv
sudo pip install tornado
sudo pip install pymongo
```

### Install MongoDB
```
sudo apt-get install mongodb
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
cd airnotifier
sudo pip install -r requirements.txt
```

### Setup AirNotifier

Copy airnotifier.conf-sample to airnotifier.conf, and change the settings accorddingly.

Run the command below to set up the initial admin user:
```
python install.py
```

### Set up IPTables rules
```
sudo vim /etc/iptables.up.rules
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

### Set up Airnotifier
```
Connect as admin/admin
Create a new application
In the application page you need to upload the certificate + key, here is what you need to do to get the two files:
Follow the steps indicated in developer.apple.com when you try to create a new Development Push Notification certificate. To summarize, in keychain you'll create a Signing Request file (it will also generate a public and private key) and upload it to developer.apple.com.
The download the generated certificate.cer and double click on it to install it in keychain.
Convert the cer file into a pem file
openssl x509 -in apnscertificate.cer -inform der -out apnscertificate.pem
From keychain export the private key in key.p12 (you'll need to enter an export password). This private key has for name what you enter as "Common name" in during the signing request generation,
Extract the key from this p12 file:
openssl pkcs12 -in privatekey.p12 -nocerts -out privatekey.key
At this moment you have to enter the password and add a new PEM phrase
Remove the PEM phrase from the key:
openssl rsa -in privatekey.key -out privatekey.key
Upload both apnscertificate.pem and privatekey.key to Airnotifier.
Launch the server, no error message should appear.
```

Possible error:
The server loop on/off => firewall issue
