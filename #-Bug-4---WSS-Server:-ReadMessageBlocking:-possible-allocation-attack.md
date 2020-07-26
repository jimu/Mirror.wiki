Given a Linux Mirror project with only with the Websockets Transport component  
AND `SECURE` is checked on the Websocket Transport Inspector panel
* When the server starts  
  * the server logs this message even though the Telepathy Component is not present in the project:

      `TelepathyTransport initialized!`

* When a client tries to connect
  * the client's connection fails immediately
  * and the server outputs this message:
    
      `ReadMessageBlocking: possible allocation attack with a header of: 369295618 bytes.`


# Screenshots

## Secure checkbox is checked and the only transport is Websockets

![Mirror Bug 4 - Editor Screenshot](https://www.jimu.net/images/pong/ss024inspector.png)  

## Secure is checked so we're Building WSS  
![Mirror Bug 4 - Inspector Panel](https://www.jimu.net/images/pong/ss025inspector.png)  

## Linux server build:  

![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss026build.png)  

## Telepathy?!?

Run it and Telepathy initializes for some reason.  

When a client tries to connect, it is rejected and server spits out: "possible allocation attack..."  

![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss028SecureChecked.png)  

## Now I build without SSL

Now remove the `Secure` checkmark, so we're building just WS...  

![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss029uncheckbox.png)  

## and Telepathy disappears!  

![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss027SecureUnchecked.png)  

and WS clients _can_ connect to the server

![Mirror Bug 4 - Build settings](https://www.jimu.net/images/pong/ss030joy.png)  