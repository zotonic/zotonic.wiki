## Discussion 

With *Zynamo* we are trying to make a Zotonic server more resilient against failure of individual nodes. We do this by adding a [Dynamo](http://en.wikipedia.org/wiki/Amazon_DynamoDB) like distribution of data and services over a local network of nodes.

In a discussion between @mworrell and @mmzeeman some data points were observed:

 * Most of the Zotonic servers have ample of processing power
 * Latency is often more of an issue than processing power
 * SQL is very performant and makes it easy to build sites/datamodels
 * Uptime of individual machines is nowadays 99.5% or higher
 * Local distribution doesn't help against data center failure

Out of this discussion we came to the following notes.

## Goal

Make a web system hosting multiple sites on multiple locations. All locations work together in serving the web sites, balancing load and sharing backups. Web sites contain different data but cooperate in a federation where they share data and resources.

Notes:
- Distribute backups using (modified) p2p/torrent protocols
- Failover: start a site & load backup from network
- Distribute processing (image resizing, email decoding etc) to low load machines
- Federate content
- Publish-Subscribe for distributing content updates
- Backup/store files on cloud systems (S3, Dropbox, GreenQloud, etc)
- Scale by vertical partitioning over web servers

Federation:
- Shared logons/ authentication
- Share/distribute content
- Publish-Subscribe for cooperation

Every server needs:
- [PolderCast](http://www.cs.vu.nl/~spyros/papers/PolderCast.pdf) for distributed PubSub
- Bittorrent for distributing backups and other big files
- Every Zotonic has a DNS server for failover and location handling

Misc:
- Upload files using dropbox
