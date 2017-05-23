# Bottlenecks

On busy loaded zotonic servers you can sometimes see bottlenecks 

This can happen on busy servers which are also doing other work. In order to improve this 
situation and speed up zotonic the bottlenecks should be removed. However, just removing one 
bottleneck doesn't always improve things. It can even cause zotonic to run slower because it 
runs into new bottlenecks and other limitations. 

In this document I want to list the bottlenecks I've found so far.

## Locating Bottenecks.

Common test tools like ```ab``` and ```siege``` are too slow to trigger zotonic bottlenecks.
In order to trigger them you need a faster tools like https://github.com/giltene/wrk2 or Tsung.


***

# Closed bottlenecks

The following issues have been addresses on the master branch of Zotonic.


## Usage of Mochiweb/Webmachine with no-binaries

*We are now using Cowboy2 in combination with cow machine https://github.com/zotonic/cowmachine *

Our current http server is mochiweb combined with webmachine. We want to change this, but strangely enough it is currently not a limiting factor.

We however want to replace the current setup. We have not yet made a choice how we are going to do that. Webmachine and mochiweb are very much intertwined with zotonic. We currently use our own, tweaked, version of mochiweb and have made considerable changes to webmachine as well.

We also want to be able to embed new http additions like CSP, and CORS into the request pipeline.

  * CORS - http://www.w3.org/TR/cors/
  * CSP - https://developer.mozilla.org/en-US/docs/Web/Security/CSP

Some of our current thoughts:
 
Solution | Pro's | Cons
---------|-------|-----
Cowboy   | Used a lot. We don't have to maintain it, http2 ready (cowboy 2.0). Has file upload (default 8mb limit) | We want to tweak things, we dont't like the small-caps headers, qs as maps?. We also need to add webmachine like layer. Doesn't have logging. See also: [Proposal for using Cowboy](https://github.com/zotonic/zotonic/wiki/Proposal-for-using-Cowboy-as-the-HTTP-server)
Binary mochiweb + webmachine | Not very hard to change. It is battle tested. Nothing much changes. We can move our current file upload code | Need to add http2, and do maintenance ourselves. Logging is broken can sometimes miss things.
Elli  | Clear structure which makes debugging and tracing easy. Less code, less things that can go wrong. Logging can be added easily | Not used a lot, we need to add http2, and something webmachine like. We must implement large file uploads.

## Webmachine Access Log

All requests are logged by access logger provided by webmachine. It is quite simple, but limited in
throughput. On my MBP I can log around 4k requests per second, while zotonic can handle more.

Issue: https://github.com/zotonic/zotonic/issues/1067

All requests now log their requests to an ets buffer which is periodically flushed to the systems syslog facility.

### The Sites Dispatcher

All incoming requests flow through one process. The sites dispatcher routes the request to the right controller based on the rules found in the dispatch tables. It is just one process for the entire server.

*The dispatcher process is now replaced with compiled dispatch rules*

Issue: https://github.com/zotonic/zotonic/issues/1065 (closed)

*Next bottle necks seen are gen_server calls when initializing the `#context` for the site.
These calls go to the depcache and the z_trans_server. They could be replaced by using named ets tables.*

*The #context (and depcache) related gen_server calls have been removed.*
### Template Server

The template server does a modified check when it renders a page. This check is done by the template 
server of the site.

_We made some good progress here and in our tests the modification-time checks are not a bottle neck anymore._

Issue: https://github.com/zotonic/zotonic/issues/1068 (Closed)


### Retrieving Translation Settings

The dispatcher has to retrieve the language settings of the server. The settings are currently sent
to the depcache server of the site and is a bottleneck when the sites dispatcher bottleneck is removed.

_Fixed by memoizing retrieving the default language and timezone settings. Increased performance by a factor of 1.5_ 

Issue: https://github.com/zotonic/zotonic/issues/1069 (Closed)

 