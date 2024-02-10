# MoHH2 PSP
## ad-hoc
Currently, the only available mode playable with PPSSPP  
Tried packet capture on MoHH and MoHH2 on ad-hoc mode  
Conclusion : Ad-Hoc protocol uses different packet type, so it is **unusable**
## Infrastructure
Requires a physical PSP (there is a PPSSPP build which handles infrastructure mode, but not the PSN yet)  
After that, it would be required to create equivalent patches as on Wii to try our server (PSN handling, certificate check bypass, pw encoding bypass)  
Conclusion : we can't tell if it would end up change anything to our problem, but it will help for the PSP revival

# MoHH dedicated server installer
https://www.reddit.com/r/PSP/comments/o1fe8o/looking_for_the_dedicated_server_installer_for/?rdt=36212  
https://www.reddit.com/r/psphacks/comments/19b87nx/dedicated_server_installer_for_medal_of_honor/  

User manual (but not the .exe...) can be found here : https://web.archive.org/web/20080916163255/http://files.ea.com:80/downloads/eagames/official/moh/heroes/UHS_Files/ReadMe-NorthAmerica.txt

Conclusion: We cannot tell how helpful it would be as we couldn't get our hands on it yet

# MoH Vanguard (Wii)
This game was released close to MoHH2, it has debug symbols, but the MP was split screen only, therefore no LAN/WAN. Also the game is very different, so it has been developed by another team/studio.  
Conclusion : almost sure it is **unusable**

# Self Hosting
In the Webkit there are two modes (cf : method NetGameUtilConnect) : LISTEN (default), and CONNECT  
To set the game in CONNECT mode, replace `41` by `40` at instruction `0x8001BEB4`  
When doing so, the game can start itself without having a UDP server to send a "RAW_PACKET_CONN" packet. However, we are still disconnected, it could be because the game requires more info coming from TCP packets.

Conclusion : **plausible, but requires more work**

# Other EA games
Capturing packets on other EA games could help to find similarities and gather info.

**Tested games**  
Burnout Paradise, BF:BC2, BF3, MoH 2010, MoH AA, MoH Airborne (Revived version), NBA 07 & 08, NFS MW 2005, NFS Pro Street, NFS Underground 1 & 2, Tiger Woods 07 & 08

**Untested games yet**  
NFS Hot pursuit

**Captures from the internet**  
NFS Undercover, NFS Rivals

The only game that has some similarities (but not equality) on UDP is **<u>Burnout Paradise</u>** (NFS Most Wanted too but is more different).
It was tried to forward MoHH2 UDP packets to a Burnout Paradise host (also on NFSMW), but even if the communication is "working" the client and host don't understand each other (see branch **feature/nfsmw-packet-forward** and **feature/nfsmw-packet-forward** on the server repository).

Conclusion : almost sure it is **unusable**. Nonetheless it could help to understand MoHH2 TCP/UDP packets.