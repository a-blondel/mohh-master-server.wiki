# User Hosted Server

The MoHH Dedicated Server, also known as **UHS (User Hosted Server)**, is a software that was released by EA to allow people to host games by themselves instead of creating games on EA servers.

More about it : https://www.ign.com/articles/2006/10/06/medal-of-honor-heroes-developer-interrogation

## Download link

https://www.mediafire.com/file/gdx9eglhjfv1wfn/MOHHServerSetupNA.rar/file

## UHS Region

The only known version of the server is `MOHHServerSetupNA`, so it is designed to host games for the `US` region.
If it can host other regions (with or without a mod) needs to be investigated.

## UHS Version Info

```
VERS=PSP/MOHGPS071
SKU=MOHA
SLUS=MOHA10000
SDKVERS=4.7.0.0
BUILDDATE="Jul 25 2006"
```

## Communication with EA Nation

EA Nation acts as a master server. The UHS connects like any clients (players) using an EA account. This implies :
- TCP protocol (not HTTP) for communication with the master server
- The connection is initiated with SSL over TCP at `pspmoh07.ea.com` on port `11191`

## Files of the extracted archive

- `MOHServer.exe` : GUI of the UHS, uses `mohz.exe` for its business layer
- `mohz.exe` : CLI of the UHS, contains business layer (therefore this one must be reverse engineered)


# EA Nation Emulator

The goal is to act as the master server, communicating both with the UHS and clients (players).

## Supposed workflow

There may be more steps and errors !

1. The UHS starts, it connects to `pspmoh07.ea.com` on port `11191` with SSL over TCP. :warning: Even if it says that it's started on `xxxx` port that's not yet the case.
2. The master server allows the connection, and is aware that the client is a UHS because during the authentication the value of the `NAME` attribute starts with a `@`
3. The master server needs to know what game is hosted by the UHS. To do so, it sends a `+rom` packet, and the UHS will answer with a `gcre` packet including the game parameters. Before sending the gcre packet, the UDP socket of the game is actually started (or not ?).
4. The master server registers the game (setting an `IDENT` to it) and keep track of the host socket. Potentially, it also sends a packet like `+mgm` to the UHS.
5. When the client want to list the games available, the master server returns the list of alive registered UHS
6. When the client want to join a game, it sends a `gjoi` packet to the master server.
7. The master server informs the UHS of the player joining (likely with `+mgm`) and the tells the client that he is joining the session with a `+ses` packet which includes the UHS as player 0 (counts as 1 player).

## Options
The UHS doesn't act the same whether we use or not `-skipporttest` and `-easerver` options.

### `-skipporttest`
Even if the name is straight forward, the way it works is confusing.
Without this option, the server will create an UDP socket on port `9660` and send a packet to `porttest01.ea.com` like this one :
```
0000   00 00 00 05 00 00 0e 4a 00 00 00 02 4d 4f 48 41   .......J....MOHA
0010   31 30 30 30 30 00 00 00 00 00 00 00 00 00 00 00   10000...........
0020   00 00 00 00 00 00 00 00 00 00 00 00 6a 61 63 6b   ............jack
0030   30 34 31 00 00 00 00 00 00 00 00 00 00 00 00 00   041.............
0040   00 00 00 00 00 00 00 00 00 00 00 00               ............
```
The problem is that this option **also skips the creation of the socket on the port we've defined when starting the server** (`3658` by default, let's call it **default socket**).
The other problem is that if we don't use this option, then the server will crash as it's waiting for something to happen (related or not the the 'port test').

It looks like the default socket is in fact started as part of the 'test' and shutdown after being successful, and another packet actually starts the socket when the game begins. So using `-skipporttest` is safe and it bypasses the "port test" problem. 

### `-eanation`
Self explanatory, used by EA to create games on the fly based on user settings.


## Workflows

**Order and timing is important**, don't send each packet too fast or you break the workflow !

### 'User Hosted' mode with `-skipporttest`

- Send `+who` to the UHS to update the room information
- The UHS will internally handle this packet as `user` and `move`, no reply
- Send `+rom` to the UHS to trigger the begin of the hosting session
- The UHS replies with a `gcre` packet containing the game parameters, as well as starting some UDP ports (`3688`, `9999`, and a random one)
- Send `+mgm` to the UHS with data from gcre
- The UHS will internally handle this as a `game` packet and reply with `gsta` (which is litterally "*Start a game*") + `sele` + `gpss` indicating the ID of the game and its status (`G` for "*hosting a game*")
- (Optional) Send `$gps` to the UHS to get periodical info about its status
- (Optional) The UHS will periodically send `gpss` packets
- Send `+ses` to the UHS with data from gcre
- The UHS will internally handle this as a `play` packet, no reply


### 'EA Hosted' mode (`-skipporttest` doesn't change anything)

- Send `+who` to the UHS to update the room information
- The UHS will internally handle this packet as `user` and `move`, no reply
- Send `+rom` to the UHS to trigger the begin of the hosting session
- The UHS replies with a `gpss` packet telling its status (`A` for "*available to host a game*")
- (Optional) Send `$gps` to the UHS to get periodical info about its status
- (Optional) The UHS will periodically send `gpss` packets
- Send `$cre` to the UHS with the parameters of the game you will host (e.g. transfer the `gpsc` params you just got from a player)
- The UHS sends back a `gcre` packet
- Send `+mgm` to the UHS with data from $cre
- The UHS will internally handle this as a `game` packet and reply with `gsta` + `gpss` indicating the ID of the game and its status (`G` for "*hosting a game*")
- (Optional) Send `$gps` to the UHS to get periodical info about its status
- (Optional) The UHS will periodically send `gpss` packets
- Send `+ses` to the UHS containing data from $cre
- The UHS will internally handle this as a `play` packet, no reply

Both workflows have been tested with a client, and the game still doesn't start (the fact that the `3658` socket doesn't appear is surely the cause)