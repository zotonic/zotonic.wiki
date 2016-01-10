Cowboy is the most popular and well maintained web server of the moment. It is an obvious candidate for the replacement of MochiWeb in Zotonic.

This part of [issue #533](https://github.com/zotonic/zotonic/issues/533)

Below are some notes how Cowboy could be integrated in Zotonic.

## Middleware: routing

The router of Cowboy is not ideal for Zotonic’s use-case. The Zotonic dispatcher is now good, stable, and well integrated. We can replace the `cowboy_router` middleware with the Zotonic dispatcher, this is a small adaptation of the Zotonic dispatcher. 

## Middleware: handler

Replace the default handler with a new version of Webzmachine, let’s call it CowMachine.

CowMachine is a straightforward *binaryfication* of the current Webzmachine. Cowboy does have routines for parsing accept headers and cookies, we can use these instead of the Webmachine list based routines.

We also re-use our own multipart parsing, this needs adaptations on fetching the data.

We also need to change the way we send the response, this can be done using a *body function* in Cowboy.


### Alternative: REST handling by Cowboy

This will need more work as controllers will need to be adapted. Good thing is that we need to maintain less code. Problem might be that we need other behavior then currently supported in Cowboy REST.

To keep risk low and stay flexible I propose to adapt Webzmachine.

## Websocket

Need to check how we can hook into the websocket code (and upgrade behavior) of Cowboy.
The middleware handler can control this, and it is possible to return cowboy_websocket in the init call of
the handler. After this that module is used as sub protocol handler.

Note: our current websocket implementation is lifted from cowboy.

## Query arguments

Don’t use the maps-parsing, as we want to be able to have multiple arguments with the same name. Store all parsed arguments in the current list structure, but with binary key/value arguments. We probably need to add our own query string parsing, which is easy to do. 

Note: Current stable cowboy 1.1 still has proplists as query string parse result, cowboy2 has maps as qs. It is indeed possible to use you own qs parsing. This needs a small PR for cowboy 1.1 for qs in body.

For backward compatibility I propose to add the following behavior to `z_context:get_q/2` (and friends):

 * If the key argument is a string, then return the query-string value as a string.  Example: `get_q("a", Context)` will always return either `undefined` or a string.
 * Return a binary otherwise.

## HTTP Reply Headers

Cowboy always returns lowercase reply headers (content-type instead of Content-Type). We might want to enable the *onresponse* handler in Cowboy that uppercases these headers on HTTP/1.0 and HTTP/1.1 requests.

## SSL Handling / SNI

I am not aware of planned SNI (Server Name Indication) support in Cowboy. If not supported/planned then we might want to add SNI support and offer it as a merge request.

SNI is planned for ranch2 and cowboy2. https://twitter.com/lhoguin/status/677818736385073152

## Logging

Q: How does that work?
A: http://ninenines.eu/docs/en/cowboy/HEAD/guide/middlewares/

## Low-level Connection Handling

Low-level connections are handled by ranch.

Ranch has an acceptor bottleneck. All request processes are supervised and are added to a single supervisor via a gen_server:call. See: https://github.com/ninenines/ranch/blob/master/src/ranch_server.erl#L65 
Note that acceptors are prespawned, but new requests still wait until a replacement acceptor is started.

Emfile handling should be done differently. Now its slows accepting new requests, but this doensn't give good backpressure nor fix the problem. Simply crashing and dropping all open sockets works better. See: https://github.com/ninenines/ranch/blob/828ca8939b9f71af4416eff06a453f30ce95ceb3/src/ranch_acceptor.erl#L38

SSL acceptor already avoids slow ssl accept problem. This is an issue in elli. We also fixed this in our mochiweb


