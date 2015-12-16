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





