## Send Notifications

### POST
URL: http://localhost:8000/api/v2/push

```
Accept:application/json
Host:localhost:8000
X-AN-APP-NAME: moodle
X-AN-APP-KEY: XXXXXXXXXXXX

{
    "device": "ios",
    "token": "FE66489F304DC75B8D6E8200DFF8A456E8DAEACEC428B427E9518741C92C6660",
    "alert": "Hello from AirNotifier",
    "sound": "Submarine.aiff",
    "badge": 1
}
```
### Response

```
HTTP/1.1 202 ACCEPTED
Content-Length: 16
Content-Type: application/json; charset=utf-8
Server: TornadoServer/2.2
```

## Tokens

### Add

```
POST /api/v2/tokens
Accept:application/json
Host:localhost:8000
X-AN-APP-NAME: moodle
X-AN-APP-KEY: XXXXXXXXXXXX
{
  "device":"ios",
  "token":"id192809sdfi23uwdifj",
  "chanel":"default"
}
```
### Response
```
    HTTP/1.1 200 OK
    Content-Length: 16
    X-Powered-By: AirNotifier/1.0
    Content-Type: application/json; charset=utf-8
    Server: TornadoServer/2.2
```
## Delete

### Request (DELETE)

```
DELETE /api/v2/tokens/xxxxxxxxxxxxxxxxxxxxxxxx
Accept:application/json
Host:localhost:8000
X-AN-APP-NAME: moodle
X-AN-APP-KEY: XXX
```
### Response

    HTTP/1.1 200 OK
    Content-Length: 16
    X-Powered-By: AirNotifier/1.0
    Content-Type: application/json; charset=utf-8
    Server: TornadoServer/2.2
