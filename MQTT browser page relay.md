How to relay messages to, from, and between browser pages.

## Problem

We want to be able to

 * publish to a topic on a page in a browser
 * subscribe to a topic on a page in a browser

And:

 * The publisher/subscriber can be the server and another page

## Proposal 1: communicate via special topics

Subscribe to `~site/pagesession/APageId/foo/bar`
Will:
 * On server: 
    - subscribes to the topic `~site/pagesession/APageId/foo/bar`
 * On page:
    - add subscriber to `~pagesession/foo/bar` on the page
    - relays messages to server topic `~site/pagesession/APageId/foo/bar`

This is done with special code recognizing the subscription, and ensuring the relay is in place.

### Cleaning up relays and page topics

Page topic subscriptions MUST be handled by an intermediate process, which is linked to the page process.
This is ensured in the `z_mqtt` subscription API by always starting a middleman process for these subscriptions.

If the page process goes down, all relays on the page itself will be canceled.

The page process must monitor relaying processes, if one exits then the corresponding relay in the browser's page must be canceled.

Each page install a *last-will*, which will send a `'down'` message to its `~site/pagesession/PageId` topic. Other processes MUST unsubscribe if this message arrives.

### Stopping endless relays

It is possible that a relayed message will be relayed again by a page (and so on).

We stop this in the browser by setting the attribute `is_relayed` on every received message, and refusing subsequent relay of any such message.

## Proposal 2: direct coupling to page processes

This is a simpler solution that proposal (1) above, though less generic.

### Subscribe to `~site/foo/bar` on a page

Call the function `z_mqtt:subscribe_page(OptPageId, "~site/foo/bar", {M,F}|Pid(), Context)`, this will:

 * The page process will start monitoring the (optional) subscribing process.
 * If subscriber goes down, the page is notified, and the topic might be removed (if no other subscribers for the same topic)
 * The page casts one time per subscription topic to the page process, the page process multi-casts to the subscribers

### Publish to a page

Call the function `z_mqtt:publish_page(OptPageId, "~site/foo/bar", Msg, Context)`, this will:

 * Lookup the page pid()
 * Relay the message to the page process (similar to subscriptions by the page)

### Page subscribes to another page

Special Javascript subscription function: `subscribe_page(page_id, topic, callback)`. This is handled by the event handler calling `z_mqtt:subscribe_page/3` with the page process as receiver of the messages.

### Page publishes to another page

Special Javascript publish function: `publish_page(page_id, topic, message)`. This is handled by postback handler calling z_mqtt.

