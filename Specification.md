# AirNotifier

## Overview
Apple push notification service requires a server to send information to APNS server, an iOS device, an app registered to receive notification.

![Work flow](http://www.gliffy.com/pubdoc/2962568/L.png)

1. Launch the iOS app, the app registers itself to iOS, this requires iOS request a device token from APNS:
```
[[UIApplication sharedApplication] registerForRemoteNotificationTypes: (UIRemoteNotificationTypeBadge | UIRemoteNotificationTypeSound | UIRemoteNotificationTypeAlert)];
```

2. APNS server sends a device token to iOS, this is the identifier of your device, after this, APNS and your device will keep a long pull connection, if APNS gets anything interesting, it will send bytes to your device, the app will get notification

3. How Moodle site sends messages to the app? After the previous step, Moodle app have to send the device token back to Moodle site, Moodle site needs somehow associate this token with user account

4. Since moodle app have to support multi-sites, and only one server can talk with APNS, so we have to create one central server to accept all incoming notificaiton requests, the individual moodle site sends device token and notification to Moodle notification server, then Moodle server will forward the message to APNS.

5. APNS receives the notifcation then sends to users

## Security and architecture of notifcaiton server

- AirNotifier requires provider sites to be registered and verified to send message, we need to issue OAuth key and secret for this purpose
- If this server is widely used worldwide (very likely), the most time the server will be waiting for APNS response, just imagine thousands of messages coming in, but the php script still hanging there waiting for APNS response, it has to be **fast**. We may consider use non-blocking web server, [node.js](http://nodejs.org) or [tornado](http://www.tornadoweb.org/)
- It doesn't need database, we only need to keep a queen then send them all out, a simple NoSQL server can do the job