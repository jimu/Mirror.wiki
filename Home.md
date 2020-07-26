## Build Configurations

| Name | Build Target | Server Only | Transport |
|-|-|-|-|
| PCWS | PC | | Websockets without SSL |
| PCServerWS | PC | Server Only | Websockets without SSL |
| WebglWS | WebGL | | Websockets without SSL |
| LinuxServerWS | Linux | Server Only | Websockets without SSL |
| WebglWSS | WebGL | | Websockets with SSL |
| LinuxServerWSS | Linux | Server Only | Websockets with SSL |

# Machine Configurations

| Name | OS | Kernel | Browser | CPU | Mem |
|-|-|-|-|-|-|
| J1152 | Win10 Pro x64 | 1909 Build 18363.836 | Chrome 83.0.4103.116 x64 | Intel i5-6500 @ 3.2GHz | 32GB |
| J1050 | Win10 Pro x64 | 1909 Build 18363.836 | Chrome 84.0.4147.89  x64 | Intel i5-4590 @ 3.3GHz | 20GB |
| Osaka | CentOS 8.1.1911 | Linux 4.18.0-147.el8.x86_64 x86_64 | n/a | Intel i5-6500 CPU @ 3.20GHz | 8GB |


# Bug 1 Case a - Paddle drift on two WebGL clients

Each WebGL player's paddles drifts slowly toward middle of screen, though the player's own paddle appears in the correct column.  The Server bounces ball between drifted paddle positions. Ball passes through paddles drawn in the correct column;

| Role   | Build      | Machine  | OS           | Status            | Screenshot |
|--------|------------|----------|--------------|-------------------|------------|
| server | PCServerWS | J1152    | Win10        | No errors logged  | [Screenshot](https://www.jimu.net/images/pong/ss003.png) |
| client | WebglWS    | J1152    | Win10/Chrome | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss001.png) |
| client | WebglWS    | J1152    | Win10/Chrome | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss002.png) |

![Mirror Bug 1 - Client 1 screenshot](https://www.jimu.net/images/pong/ss004.png)

# Bug 1 Case b - PC vs WebGL

I disconnect one WebGL client and have a PC Build client connect to the server. The server treats the WebGL client's paddle in the drifted position. The ball bounces through the WebGL player's paddle.

As I play, the PC client seems to experience no drift. However after a few minutes, the PC paddle can be seen on the other player's screen (the webgl client) to be drifting up and to the left (northwest drift).  After a while it starts to drift north and then northeast

| Role   | Build      | Machine  | OS         | Status            | Screenshot |
|--------|------------|----------|------------|-------------------|------------|
| server | PCServerWS | J1152    | Win10Pro32 | command line      | No errors logged  |   |
| client | WebglWS    | J1152    | Win10Pro32 | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss006.png) [#2](https://www.jimu.net/images/pong/ss008webgl2.png) |
| client | PCWS       | J1152    | Win10Pro32 | Paddle drift (less) | [Screenshot](https://www.jimu.net/images/pong/ss005.png) [#2](https://www.jimu.net/images/pong/ss007pc2.png) |

![Mirror Bug 1 - Client 1 screenshot](https://www.jimu.net/images/pong/ss009.png)


# Bug 1 Case c - PC vs WebGL with Linux Server
I now swap the `PC Server only build` with a `Linux Server only build` running on my linux server @ 192.168.254.234. I didn't restart either of the clients, just disconnected from localhost and then connected to linux server.  It runs fine for a few minutes, but then the WebGL client paddle location starts to drift east toward the opponent. Another 4-5 minutes, and the Windows client's paddle starts to drift toward the opponent too.

| Role   | Build         | Machine | OS         | Status            | Screenshot |
|--------|---------------|---------|------------|-------------------|------------|
| server | LinuxServerWS | osaka   | Linux      | command line      | [Screenshot](https://www.jimu.net/images/pong/ss010linuxserv.png) |
| client | WebglWS       | J1152   | W10/Chrome | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss012webgl.png) |
| client | PCWS          | J1152   | W10        | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss011pc.png)  |

# Bug 1 Case d - WebGL-WSS vs WebGL-WSS with Apache WSS-to-WS Proxy on port 7777 to Linux Server (port 7778)

* The server is running WS on port 7778. The build did not configure a certificate
* The clients are running WSS on port 7777. This build also did not configure a certificate
* Unfortunately, both clients paddles are still drifting

| Role   | Build         | Machine | OS         | Status            | Screenshot |
|--------|---------------|---------|------------|-------------------|------------|
| server | LinuxServerWS | osaka   | Linux      | command line      | [Screenshot](https://www.jimu.net/images/pong/ss014.png) |
| server | Apache        | osaka   | Linux      | command line      | [Screenshot](https://www.jimu.net/images/pong/ss015.png) |
| client | WebglWS       | J1152   | W10/Chrome | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss016.png) |
| client | WebglWS       | J1152   | W10        | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss017.png) |

# Bug 1 Case e - WebGL-WSS vs PC-WSS with Apache WSS-to-WS Proxy on port 7777 to Linux Server (port 7778)

* PC WSS build runs without certificate and can play against WebGL client

| Role   | Build         | Machine | OS         | Status            | Screenshot |
|--------|---------------|---------|------------|-------------------|------------|
| server | LinuxServerWS | osaka   | Linux      | command line      |   |
| server | Apache        | osaka   | Linux      | command line      |   |
| client | WebglWS       | J1152   | W10/Chrome | Paddle drift      |   |
| client | PCWS          | J1152   | W10        | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss018.png) |



* PC WSS build runs without certificate and can play against WebGL client connecting from github host

| Role   | Build         | Machine | OS         | Status            | Screenshot |
|--------|---------------|---------|------------|-------------------|------------|
| server | LinuxServerWS | osaka   | Linux      | command line      |   |
| server | Apache        | osaka   | Linux      | command line      |   |
| client | PCWS          | J1152   | W10        | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss022.png)   |
| client | WebglWS       | J1050   | W10/Chrome | Paddle drift      | [Screenshot](https://www.jimu.net/images/pong/ss021.png) |

Drift.  lag seems increased, possibly due to using remote desktop to J1050

# Bug 2 - 3 players connect and there are 3 paddles
[Screenshot](https://www.jimu.net/images/pong/ss019.png) 

# Bug 3 - Client tries to connect to a non-existent server. When user hits cancel, an uncaught exception is thrown.
[Screenshot](https://www.jimu.net/images/pong/ss020.png) 

# Bug 4 - WSS Server: ReadMessageBlocking: possible allocation attack with a header of: 369295618 bytes.

Server Output:

      [jimu@osaka LinuxServerWSS]$ ./LinuxServerWSS.x86_64
      Set current directory to /home/jimu/mirror/LinuxServerWSS
      Found path: /home/jimu/mirror/LinuxServerWSS/LinuxServerWSS.x86_64
      Mono path[0] = '/home/jimu/mirror/LinuxServerWSS/LinuxServerWSS_Data/Managed'
      Mono config path = '/home/jimu/mirror/LinuxServerWSS/LinuxServerWSS_Data/MonoBleedingEdge/etc'
      Initialize engine version: 2019.4.4f1 (1f1dac67805b)
      [Subsystems] Discovering subsystems at path /home/jimu/mirror/LinuxServerWSS/LinuxServerWSS_Data/UnitySubsystems
      Forcing GfxDevice: Null
      GfxDevice: creating device client; threaded=0
      NullGfxDevice:
	  Version:  NULL 1.0 [1.0]
	  Renderer: Null Device
	  Vendor:   Unity Technologies
      Begin MonoManager ReloadAssembly
      - Completed reload, in  0.054 seconds
      Websocket transport initialized!
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)
      
      UnloadTime: 0.363994 ms
      TelepathyTransport initialized!
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)
      
      Server: Start port=7777
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)
      
      Server: listening port=7777
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)
      
      ReadMessageBlocking: possible allocation attack with a header of: 369295618 bytes.
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)
      
      ReadMessageBlocking: possible allocation attack with a header of: 369295618 bytes.
      (Filename: ./Runtime/Export/Debug/Debug.bindings.h Line: 35)

## Secure Build
Secure checkbox is checked
![Mirror Bug 4 - Editor Screenshot](https://www.jimu.net/images/pong/ss024inspector.png)  

See, Secure is checked so we're Building WSS  
![Mirror Bug 4 - Inspector Panel](https://www.jimu.net/images/pong/ss025inspector.png)  

Linux server build:  
![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss026build.png)  

Run it and Telepathy initializes for some reason.  
When a client tries to connect, it is rejected and server spits out: "possible allocation attack..."  
![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss028SecureChecked.png)  

## Remove WSS
Now remove the `Secure` checkmark, so we're building just WS...  
![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss029uncheckbox.png)  
... and Telepathy disappears!  
![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss027SecureUnchecked.png)  
and WS clients _can_ connect to the server

