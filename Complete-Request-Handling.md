Complete Request Handling

It is desirable to have per-site pluggable handling of complete requests for:

1. Logging. 
2. Tracing responses to a specific ip or user.
2. Stats Collection.
3. Rate Limiters.

This could be done by:

Adding a `#request_complete` notification when `webzmachine` has sent back a reply to the user. 

The site can start modules to do custom logging, stats collection and a lot more.

It could do so by adding.

```erlang
z_notifier:notify(#request_complete{...}, z:c(Host))
```

to `log_access` in `z_stats`.

The stats collection itself could then be made pluggable. Sites who don't want stats collection can turn it of. If someone has special needs, it can implement it in a separate module.
