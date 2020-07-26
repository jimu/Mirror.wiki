**Configurations:**

| Name | Build Target | Server Only | Transport |
|-|-|-|-|
| PCWS | PC | | Websockets without SSL |
| PCServerWS | PC | Server Only | Websockets without SSL |
| WebglWS | WebGL | | Websockets without SSL |
| LinuxServerWS | Linux | Server Only | Websockets without SSL |

# Bug 1 - Paddle drift on two WebGL clients

Each WebGL player's paddles drifts slowly toward middle of screen, though the player's own paddle appears in the correct column.  The Server bounces ball between drifted paddle positions. Ball passes through paddles drawn in the correct column;

| Role   | Build      | Machine  | OS         | Browser                  | Status            | Screenshot |
|--------|------------|----------|------------|--------------------------|-------------------|------------|
| server | PCServerWS | J1152    | Win10Pro32 | command line             | No errors logged  | [Screenshot](https://www.jimu.net/images/pong/ss003.png) |
| client | WebglWS    | J1152    | Win10Pro32 | Chrome 83.0.4103.116 x64 | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss001.png) |
| client | WebglWS    | J1152    | Win10Pro32 | Chrome 83.0.4103.116 x64 | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss002.png) |

![Mirror Bug 1 - Client 1 screenshot](https://www.jimu.net/images/pong/ss004.png)

# Bug 1a - PC vs WebGL

I disconnect one WebGL client and have a PC Build client connect to the server. The server treats the WebGL client's paddle in the drifted position. The ball bounces through the WebGL player's paddle.

As I play, the PC client seems to experience no drift. However after a few minutes, the PC paddle can be seen on the other player's screen (the webgl client) to be drifting up and to the left (northwest drift).  After a while it starts to drift north and then northeast

| Role   | Build      | Machine  | OS         | Browser                  | Status            | Screenshot |
|--------|------------|----------|------------|--------------------------|-------------------|------------|
| server | PCServerWS | J1152    | Win10Pro32 | command line             | No errors logged  |   |
| client | WebglWS    | J1152    | Win10Pro32 | Chrome 83.0.4103.116 x64 | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss006.png) [#2](https://www.jimu.net/images/pong/ss008webgl2.png) |
| client | PCWS       | J1152    | Win10Pro32 | n/a                      | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss005.png) [#2](https://www.jimu.net/images/pong/ss007pc2.png) |

![Mirror Bug 1 - Client 1 screenshot](https://www.jimu.net/images/pong/ss009.png)
