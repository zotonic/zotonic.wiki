# Active LiveView

Idea:

 * Server side rendering
 * Push stream of updates to client(s)
 * Client patches the DOM with the new HTML

### Step 1:

Request topics from liveview model: `model/liveview/get/topics/<label>`

    {
        "status": "ok",
        "topics": {
            "keyframe": "model/liveview/event/<renderer-ref>/frame",
            "diff": "model/liveview/event/<renderer-ref>/diff"
        }
    }

### Step 2: subscribe to the topics

The `frame` is published every N secs and is received upon subscribing to the topic:

    {
        "frame_id": "1573635673.456",
        "html": "...."
    }

The `delta` is always a diff with the last frame.

    {
        "frame_id": "1573635673.456",
        "diff": [ ... ]
    }


## Processes

We will have multiple processes:

 * Process for access control, deciding which starts the renderers and decides which renderer to user per user
 * Process for the model activity and state changes, this publishes to a `state` topic
 * Process for rendering, one per acl-ref and/or language, subscribed to a `state` topic
 * All processes grouped under a single supervisor. One supervisor per `label`.

We have a server side process rendering the html and responding to the relevant topics or other inputs to rerender the html.

## Diff

The diff is a list of instructions.

   "c" for copy
   "s" for skip
   "i" for insert

Example:

```json
["c", 100, "s", 51, "i", "<b>Hello World</b>", "c", 57]
```

Which means, copy 100 characters from the current document to the new, skip 51 characters from the current document, insert "<b>Hello World</b>", and copy 57 characters from the current document to the new one.

# Existing Solution

Below is the initial design idea for the current `{% live ... %}` tag.

This tags subscribes to topics and then requests an update of an element if a message is received on the topics.

## Introduction

There is a need to keep displayed information in sync with updates on the server.

Examples are:

 * A list displaying collection items
 * A list with recent news
 * The text and other properties of a changing article

The idea is to start with a simple implementation, leaving room for more advanced versions using libraries like react.js or diff-match-patch based data synchronization.

## New DTL Tags

Idea is to add some new tags. They should generate HTML elements and subscribe to change events that are sent via the MQTT pubsub infrastructure. Received messages should trigger (re-)rendering of the templates and replace the affected parts in the DOM tree.

### Tag to generate a live template

``
{% live topic=id topic="my/topic" template="detail.tpl" id=id %}
``

The template `detail.tpl` will have access to all variables passed via the arguments. The template is re-rendered if a message is published to one of the `vary` topics. The re-render will include all variables and also the special variable `z_message`, this variable contains the message that triggered the re-rendering.

### Insert new content

New content can be inserted by completely rendering a template with all content or by defining a placeholder for the newly generated content. The latter should react on a specific topic for insertions to collections, categories or other types of data.

To insert new content at the top of a list:

``
{% live where="top" topic=id vary="some/topic/chat/new" template="…" %}
``

The newly generated template will be inserted below the `live` tag.

## Generated HTML

The `{% live %}` tag generates `div` elements. The element can be changed by using the `element` argument:

``
{% live element="span" … %}
``

If you don't want an element then pass `""` as the name of the element and generate an element yourself.
The id of the element should be set to the value of the `z_live_id` variable:

``
<li id="{{ z_live_id }}" class="my list">
</li>
``

## Pro's

* Separates display-logic from dom-manipulation.
* Cacheable (The server can cache rendered templates for use by others).
* Separation of business-logic and display-logic.
* No need for complex distributed synchronisation of business logic state between client and server. The state is on the server. (React.js doesn't have a solution for this)
* Separation of frontender and backender roles. (For react.js everything is done in javascript)
* Render html close to where the data sits.
* Easily works for internationalisation and localization.
* Same technique works for desktop, tablet and phone devices. 
