Complete Request Handling

It is desirable to have per-site pluggable handling of complete request for:

1. Logging.
2. Stats Collection.
3. Rate Limiters.

This could be done by:

Adding a `#request_complete` notification when `webzmachine` has sent back a reply to the user. 

The site can start modules to do custom logging, stats collection and a lot more.
