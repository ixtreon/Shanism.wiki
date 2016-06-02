The Network module contains the logic necessary to transmit all in-game messages via a network protocol. It is still largely work-in-progress. 

It uses the [Lidgren.Network](https://github.com/lidgren/lidgren-network-gen3) library to stream full game-frames in addition to the standard game messages over UDP. 