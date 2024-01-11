## @tic

__Received from client__

Specifies the algorithm in which data will be sent.

```
000000:  40 74 69 63 00 00 00 00 00 00 00 17 52 43 34 2b   |  @tic       RC4+
000016:  4d 44 35 2d 56 32 00 00 00 00 00 00 00 00 00 00   |  MD5-V2          
```
__Response of server__

No answer required from the server.

## @dir

__Received from client__

Specifies global info about the client.

```
000000:  40 64 69 72 00 00 00 00 00 00 00 57 56 45 52 53   |  @dir       WVERS
000016:  3d 57 49 49 2f 4d 4f 48 30 38 0a 53 4b 55 3d 4d   |  =WII/MOH08 SKU=M
000032:  4f 48 41 0a 53 4c 55 53 3d 52 4d 32 58 0a 53 44   |  OHA SLUS=RM2X SD
000048:  4b 56 45 52 53 3d 35 2e 36 2e 32 2e 30 0a 42 55   |  KVERS=5.6.2.0 BU
000064:  49 4c 44 44 41 54 45 3d 22 53 65 70 20 20 36 20   |  ILDDATE="Sep  6 
000080:  32 30 30 37 22 0a 00 00 00 00 00 00 00 00 00 00   |  2007"           
```
__Response of server__

The address / port of the TCP server, required for the upcoming communication

```
000000:  40 64 69 72 00 00 00 00 00 00 00 5c 41 44 44 52   |  @dir       \ADDR
000016:  3d 31 32 37 2e 30 2e 30 2e 31 0a 50 4f 52 54 3d   |  =127.0.0.1 PORT=
000032:  32 31 31 37 32 0a 53 45 53 53 3d 31 33 33 37 34   |  21172 SESS=13374
000048:  32 30 30 31 31 0a 4d 41 53 4b 3d 64 62 62 63 63   |  20011 MASK=dbbcc
000064:  38 31 30 35 37 61 61 37 31 38 62 62 64 61 66 65   |  81057aa718bbdafe
000080:  38 38 37 35 39 31 31 31 32 62 34 00               |  887591112b4 
```