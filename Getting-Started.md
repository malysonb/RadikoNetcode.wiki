# Getting Started

Radiko Multiplayer is a free framework made to be easy to understand the basic of multiplayer games.<br>
Feel free to use it in your game.

## Connecting to the server
We get started connecting your game to the server.

its pretty simple to do it. You just need to get your client to send a string to the server by this way:

`string message = "Hello"+'|'+PlayerName;`

**"Hello"** means that it wants to connect to the server.<br>
**'|'** is the separator of strings.<br>
**PlayerName** is the name of the player that will be sent to the server.

But be calm, there's a lot of code pre-made to help you.
**PackageManager.cs** will do all the job for you.

This way the server will translate it to an incoming new player to the server, and will create a reference in the memory to it.

Now the user is "connected" the server will send a ping request every 2 seconds,<br>
your client will need to answer that request to keep connected to the server.

If you lost more then 10 request the server will disconnect you.

## Synchronizing positions
***This page is under construction...***