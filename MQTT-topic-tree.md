### Sites

All topics are placed under a site:

```
site/:sitename/...
site/local/...
```

The `local` site always refers to the site of the current context.

The topic matching system knows about the usual top-level topics, in this way it knows how to map the following topics to the local site topic.

This means that topics like `rsc/1234` will be mapped to `site/mysite/rsc/1234`

**DISCUSSION** Should we introduce topics like `local site`, `localsession` and `localpsession`? That would prevent any *magic* happening in the routing. Then we can remove the `site/local/...` topic mappings.

### RSC changes, edit, delete

```
rsc/:id
```

### Edge inserts, deletes, order changes

```
rsc/:id/o/:predicate
rsc/:id/s/:predicate
```

Example:

```
rsc/1234/o/haspart
```


### Browser page communication

```
psession/:pageid
psession/local
```

Publishes to a page-session topic will push to that browser-page, the `local` page-session id can be used in Javascript in the browser to address the current page-session.