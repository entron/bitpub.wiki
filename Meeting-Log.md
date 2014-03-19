## March 19th 2014
The handshake with peer works now.

## March 12th 2014
We discussed other interesting topics after we finished learning bit torrent protocol.
We also discussed about the project time line. We decided to prefer to first implement enough of the bit torrent protocol to the point it can download a single torrent.


## March 5th 2014
* Parse the tracker response
* Use twisted to start connect to peers


## February 26th 2014
* Setting up python environment.
* Get the info_hash from the info dictionary in the .torrent file.
* Connect to the tracker.
However we received an error response from the server: 

'd14:failure reason63:Requested download is not authorized for use with this tracker.e'

## February 18th 2014
The first few meeting we will follow a very [nice tutorial](http://www.kristenwidman.com/blog/how-to-write-a-bittorrent-client-part-1/) about how to write a bittorrent protocol.
* read [bittorrent specification](https://wiki.theory.org/BitTorrentSpecification)
* Use Wireshark to sniff the traffic of a bittorrent session (from loading a tracker file to the complete download of a file).
* View a .torrent file in a text editor.
