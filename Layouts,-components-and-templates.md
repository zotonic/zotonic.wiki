Layouts, components and templates

Web Apps need to be able to dynamically change the page without changing the reloading the page.

This is a proposal for splitting the current template setup in different parts:

 * Base template
 * Layout
 * Components

The base template contains all basic parts of the page. Think of the HTML head, default JavaScript includes etc.

The layout contains the various blocks, columns etc. All the placeholder blocks are without content, or contain fixed content which can’t be replaced.

The components define the different components loaded into the layout’s placeholder blocks.

The combination of the above defines a page.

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
