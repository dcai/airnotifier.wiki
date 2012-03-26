## Send Notifications

### Request (POST)
    Accept:application/json
    Host:localhost:8000/notifications/
    X-AN-APP-ID: 2
    X-AN-APP-KEY: XXX

    alert=notification+message&token=xxxxxxxxxxxxxxxxxxxxxxxx

### Response

    HTTP/1.1 200 OK
    Content-Length: 16
    X-Powered-By: AirNotifier/1.0
    Content-Type: application/json; charset=utf-8
    Server: TornadoServer/2.2
    {"status": "ok"}

## Add Tokens

### Request (POST)

    Accept:application/json
    Host:localhost:8000/tokens/xxxxxxxxxxxxxxxxxxxxxxxx
    X-AN-APP-ID: 2
    X-AN-APP-KEY: XXX

### Response

    HTTP/1.1 200 OK
    Content-Length: 16
    X-Powered-By: AirNotifier/1.0
    Content-Type: application/json; charset=utf-8
    Server: TornadoServer/2.2
    {"status": "ok"}

## Delete Tokens

### Request (DELETE)

    Accept:application/json
    Host:localhost:8000/tokens/xxxxxxxxxxxxxxxxxxxxxxxx
    X-AN-APP-ID: 2
    X-AN-APP-KEY: XXX

### Response

    HTTP/1.1 200 OK
    Content-Length: 16
    X-Powered-By: AirNotifier/1.0
    Content-Type: application/json; charset=utf-8
    Server: TornadoServer/2.2
    {"status": "ok"}

## User management

### Create user (POST)

### Delete user (DELETE)

### Update User (PATCH)


## Data storage

### Add data object

### Delete Data object