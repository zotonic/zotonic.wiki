Currently the push connection is a Javascript-only push. Which was great for manipulating a page in a client.
In the same way we restricted the communication from the server to the client to the (smallest denominator of) wwwform-encoded values.

Now there is a need to push more structured and different kinds of data between the browser and the server.

This is a proposal how we can do it.

## Requirements

We discern the following requirements:

 * Push Javascript to client
 * Post forms with encoded postbacks to server
 * Post ad-hoc messages to server, route to client defined Erlang modules
 * Push MQTT messages to client
 * Post MQTT messages to server

And in the near future for real-time cooperative editing using diff-match-patch:

 * Push data patches to client
 * Push data patches to server

## Parameters / context

For any message (from or to the server/client) we need the following parameters:

 * QoS level (0, 1 or 2) according the MQTT spec
 * Message-ID
 * Flag for Page, Session or User level message
 * Timestamp (msec since 1970-01-01)
 * Content-type of message (submit, postback, mqtt, etc etc)
 * Encoding  (wwwform-encoded, UBF-A, JSON)
 * Opaque data

The above is encoded in UBF-A as a `#zmsg_v1{}` record.

On the server and the client we can register handlers for the different kinds of messages.

## Queueing

The client and the server both maintain a queue of messages.
Messages are tried to be delivered in the correct order, though this is not guaranteed.

There is a maximum queue size and messages will be dropped if the queue size is exceeded.
Queueing a message with a QoS of 1 or 2 to a full queue will result in a fatal error. 
Queueing a QoS 0 message to a full queue will drop the oldest QoS 0 message in the queue.

In case of memory restrictions the server and/or client can start dropping queued QoS level 0 messages.

On the server there are multiple queues:

 * User
 * Session
 * Page

All messages will be queued at the appropriate level, messages can be dropped if a session stops, a page is closed or an user logs off.

In the future we could make User messages persistent.

Queueing a message with the same Message-ID as an existing queued message will replace the earlier queued message.