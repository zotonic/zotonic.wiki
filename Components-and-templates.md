Components and Incremental Dom for Zotonic
==========================================

We have the need for incremental updates and active components on Zotonic generated web pages.

This compares to a variant of single page applications.


Requirements
------------

1. Leverage server side templates
2. Server- *and* client-side state, which are separate models
3. Continuation of component state between page "loads"
4. String decoupling between state and view


Libraries & methods
-------------------

We think that we can accomplish this using:

 * SAM.js for components and client state (http://sam.js.org), see also: http://meiosis.js.org (uses SAM pattern)
  * See also https://www.infoq.com/articles/no-more-mvc-frameworks for a background on SAM and ideas of coupling a client side SAM and server side SAM (fig. 9 and 10)
 * Incremental DOM (https://github.com/google/incremental-dom)
 * Modification of the template compiler for client side templates
 * Client side HTML tokenizer to map from HTML text to Incremental DOM actions. See: https://github.com/tildeio/simple-html-tokenizer or https://github.com/substack/html-tokenize. 

**Notes**

Currently I'm testing incremental-dom in production. So far the library works nice and reliable. It is also relatively small. I've looked at already available tokenizers. I'm not sure about the ones mentioned above and others I've found. Maybe it is better to write our own tokenizer by following the implementation tokenizer in the mochiweb. It has proven to be reliable.

Components lifetime
-------------------

Components are Javascript objects.
They are tied to zero or more DOM elements for their views.

Components are modeled after the SAM pattern and have:

 * A client side model
 * Actions tied to MQTT topics (indirect to DOM events)
 * Zero or more views in the DOM
 * Initial views can be server generated inside the designated DOM elements
 * Views in the DOM are linked to a component using the component name and a component id

Note that components can exist without any view, and can have a varying number of views.
The component decides when it should terminate or hibernate.

On initial page load the user-agent loads a complete HTML page.
The user-agent renders this page in the normal way.
The components are attached by javascript running on DOM-ready.
The initial nodes have a class of *do_component*, with an additional
*data-component* attribute for the name of the component.

    <div class="do_component" data-component="my-component" data-component-id="xyz">
        ... initial html ...
    </div>

The *data-component-id* is used to have multiple incarnations of the same component
code with views in different DOM elements. If no *data-component-id* is given then it defaults
to `default`.

On page update, the generated Incremental DOM *update* function sees that this is a component
(using the do_component class), and checks the component registry if the component is already running.

If the component is running then this DOM node is registered with the component.
If the component is not running then it will be scheduled for initialization after the DOM
has been synchronized by Incremental DOM.

See also:

https://github.com/google/incremental-dom/issues/289#issuecomment-238313847




Client and server-side templates
--------------------------------

All templates can be rendered on the server. Some templates can also be rendered on the client.

Client side templates are compiled by the server to an intermediate form:

 * Compiled to a datastructure that can be easily interpreted (matched Yecc output)
 * Translatable strings are replaced with the correct language versions
 * Server side models are evaluated.
 * Client side models (`cm.somemodel.foo.bar`) are left as-is
 * The client template (and server side update template) generates a html text
 * The HTML text is parsed for tags and then used for the Incremental DOM update routine

**Discussion:** how to map the *cm* model to the component model. Maybe the template is executed in the context of a component?

When evaluating there is a variable `render_env` which is set to one of `page`, `update` or `client`.
In this way the template can make choices about the generated HTML text.

Any client-side expression referring to the *render_env* is evaluated during compile time, this makes
it possible to have client or server side alternatives in a single template.

Not all filters are available on the client.

The client can also decide to render a template on the server, optionally passing client state to the server.
The result of this render is published to a topic the client passes with the render request.

**Nota bene:** For this we need to add ACL checks to templates, otherwise non admin users could render templates that show secure (configuration) information.

**Discussion/Idea** Instead of programming the component's state and transitions in javascript the component could be defined in a XML document which can be compiled into js, or directly interpreted.

```xml
<samxml xmlns="" version="1.0">
    <datamodel> 
        <!-- the data model -->
    </datamodel>
    <state>
        <!-- Defines the state predicates -->
    </state>
    <actions>
        <!-- Defines the actions of the component -->
    </actions>
    <receive>
        <!-- Handles datamodel change proposals -->
    </receive>
    <next-action>
        <!-- Invokes automatic actions based on the state -->
    </next-action>
    <view>
        <!-- View definition based on the state of the component -->
    </view>
</samxml>
```

Components and DOM events
-------------------------

The components are called via publish actions on topics.
The publications are triggered by straight forward javascript handlers like onclick:

    <button onclick="zpub('~component/topic')">...</button>

This makes the html straightforward and the coupling between views and component very loose.

The `~component` topic is translated to `~pagesession/my-component/default/topic` where *my-component* is the name of the closest component, and *default* is the id of that closest component. 

The SAM component subscribes for its actions to topics, or just to the wildcard topic for
the component ("~pagesession/my-component/default/#")

The message posted is:

    { type: "dom-event", event: event }

Where *event* is the original event triggering the publication.
The component action routines can map these events to the actions.


Intra component communciation
-----------------------------

Components can communicate with each other via "~pagesession" topics. In order to get interoperable
components we need to define a topic tree for UI level events. For example: when you have component A 
and component B displayed on the screen, each with a separate popup menu users expect the popup of 
component A to disappear when the user clicks on component B's menu.


Navigation
----------

If the user navigates to another page within the site, we:

 * Intercept the new location
 * Send the new location to the server for dispatching
 * The server returns information about the protocol, controller and base template

If the base template, controller and protocol didn't change, then we incrementally load the new page.
The page is rendered with the *render_env* set to *update*. This can skip the html head section and
changes the behaviour of lib tags to call incremental load routines. The returned HTML output is
passed to the incremental DOM routines to update the DOM and components.

If the base template, controller or protocol did change, then we reload the window using the new location.




***

# Previous page (for historical reference and discussion)

Layouts, components and templates

Web Apps need to be able to dynamically change the page without changing the reloading the page.

This is a proposal for splitting the current template setup in different parts:

 * Base template
 * Layout
 * Components

The base template contains all basic parts of the page. Think of the HTML head, default JavaScript includes etc.

The layout contains the various blocks, columns etc. All the placeholder blocks are without content, or contain fixed content which can’t be replaced.

The components define the different items loaded into the layout’s placeholder blocks. A component is a discrete, reuseable, possibly interactive, element with possibly server side support. Components have their own logic.

## Initial page load

The initial page is loaded like in the current situation. The top template with the components selects the layout and all components on the page. The layout defines the default base template, if not overruled.

The rendered page is returned to the browser for display.

## Loading a new page

In the browser all location changes are intercepted using the PushState API. The new URL is sent to the server for dispatch. The server returns the names of the new base, layout and components.

If the base changes then the browser is redirected to the new page.

If the layout changes then the browser stays on the page, rearranges the components in the new layout, and loads any missing components from the server.

If only components change then new components are loaded and old ones are either discarded or set to offscreen state. This state is useful for components that need to keep track of state for a possible later re-invocation, think of chat components.

## Components

Components are normal templates. They contain:

 * lib-tags for JavaScript and CSS includes
 * A block with HTML content
 * JavaScript template tag with JavaScript that needs to be executed on load

The browser will load all required new JavaScript and CSS files before inserting the HTML and executing the content load.

### Components and State

The main reason why components are so useful to have is that they can handle state on the 
browser. The component's UI can change it's view based on this state. 

This is especially the case for single page applications. The client side implementation for single page application for instance, contains routing code, which is traditionally found on the server side.

In order to define stateful components, new template constructs especially designed to define states and state-transitions may be needed. These template constructs can be used to generate
javascript code handling the state transitions of the component. The views of the component can 
be changed based on its current state. Ideally the same constructs can be used to generate server-side
state machines to handle the interaction between server side servies or even components on different
pages. 