I am working on integrating topic based messaging in Zotonic.

## Objectives

 * Messaging between server and client (and vice versa)
 * Internal messaging based on topics (especially wildcards)
 * Messaging between sites
 * External access to the messaging system

## Messaging Software

After some consideration I have decided for MQTT, main reasons:

 * Good for variable latency and quality connections
 * Simple but with (still) some interesting features
 * Industry support (used for sensor networks)
 * Topic based routing, with simple (but good enough) wildcards
 * There is an Erlang implementation (emqtt)
 * Some Javascript support is available

Book about QMTT: http://www.redbooks.ibm.com/abstracts/sg248054.html

## Implementation

Main points in the implementation:

 * A topic exchange in the server
 * Exchange is central for all sites, with a topic tree per site
 * A topic exchange in the browser
 * Browser can subscribe to topics on the server
 * Server can subscribe to topics on the browser
 * Server/browser transport over websocket and comet/postback
 * Easy to subscribe modules to topics using special exported function names (like with observe_ functions)

It should be possible (for an admin) to subscribe to topics in the browser that normally only stay in the browser itself. This greatly enhances insight into what is happening.

## Topic tree

I propose the following topic tree:

    $SYS$
    public/...
    auth/...
    site/sitename/...
    site/sitename/public
    site/sitename/public/...
    site/sitename/auth
    site/sitename/auth/...
    site/sitename/page
    site/sitename/page/...
    site/sitename/user
    site/sitename/user/...

And in the browser:

    foo/bar
    /foo/bar

In the browser, all topics starting with `/` are forwarded to the server.
All other topics are published within the browser.
Topics with the site prefix, like `site/sitename/foo/bar` are translated to `/foo/bar` when forwarded by the server to the browser.

With this structure every open page can be reached, and we can send something to all open pages/sessions of a particular user (or session).


## Module topic subscription

A module can have functions whose name start with `mqtt:`:

    -spec 'mqtt:some/topic/path'( binary(), #mqtt_msg{}, pid(), #context{} ) -> any().
    'mqtt:some/topic/path'( Topic, Msg, ModulePid, Context )

This will subscribe the module to any messages matching the topic path. `ModulePid` is the Pid of the module’s process. 

The subscription is done with an intermediate process linked to the module’s process. The module is automatically unsubscribed on deactivations or crashes.

If the topic starts with `//` then it will match the root of the systems's topic tree. If it starts with anything else then `site/sitename/` will be prefixed.

## Access Control and Authentication

The MQTT socket is only accessible for users with valid authentication, for this we couple emqtt to the Zotonic authentication system. The sitename **must** be added to the username, as we are multiplexing sites. If the username is not prefixed, then the default site is assumed. Proposal is to use e-mail like postfixing: `username@sitename` or `username@mysite.com`

The user `@sitename` (or `@mysite.com`) can authenticate with an empty password. This anonymous user will have access to the `public` topics. Anonymous access can be disabled in the site configuration.

For security we need to add some extra access control on topics, which should be done on publish & subscribe, as at that moment we know which user is performing the action.

We can use the usual Zotonic access control notification for this, adding a `#acl_mq_topic{}` check. *Need to look into details for the addition with the least impact*

The `site/+/public/#` and `public/#` topics are always available, for any known user.
All other topics will be plugged into the access control, so that we can check on publish and subscribe actions on those topics.

The `site/+/auth/#` and `auth/#` topics are available for any authenticated user.

## Transport uses UBF

When messages are transported over TCP/IP we encode them using UBF. The UBF javascript library of channel.me will be open-sourced for this purpose.

UBF is much more compact than JSON, and enables better encoding of Erlang tuples. Which will simplify communication of more specialized data types.

On the Javascript side we might want to be able to register specialized UBF-tuple/object serializes/de-serializers.