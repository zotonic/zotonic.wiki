### Sites

All topics are placed under a site:

```
site/:sitename/...
```

The current site in the context is referenced in a unix-like manner: 

```
~site/...
```

There are a few more other special of these topic aliases. These are recognizable because they start with a `~`:

```
~site/
~user/
~session/
~pagesession/
```

This means that topics like `~site/rsc/1234` will be mapped to `site/mysite/rsc/1234` when the current site is `mysite`.

**QUESTION** - We probably want to extend this idea further. When modules have their own topic tree, that should go under: `site/:sitename/:mod_modulename/...` which could be addressed like `~mod_modulename/...`

For example:

`~mod_backup/backup_ready` maps to `site/mysite/mod_backup/backup_ready` when `mysite` is the current site in the context.

### RSC changes, edit, delete

```
~site/rsc/:id
```

### Edge inserts, deletes, order changes

```
~site/rsc/:id/o/:predicate
~site/rsc/:id/s/:predicate
```

Example:

```
~site/rsc/1234/o/haspart
```


### Browser page communication

```
site/:sitename/pagesession/:pageid
```

Publishes to a page-session topic will push to that browser-page.

The current page session id (the "local" one), can be published to by using the `~pagesession/` alias.