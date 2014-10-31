#Redirection
There are 2 kinds of directions that can done, one through pages and other through controllers.
##Redirection in pages
### automatic redirection
    {% wire action={redirect location="/location"} %}
### redirection using button
    {% button text="home" action={redirect location="/"} %}

redirect back in history

    {% button text="Back" action={redirect back} %}

##Redirection in templates
     z_render:wire({redirect, [{location, "/location"}]}, Context)


#Using z_render to render template
z_render module is used to render a template a template and in the process of doing so one can do various things. Here we will see a few fuctions : 

        z_render:appear_replace("element_id", "<h1 align='center'> Return Value !</h1>", Context)

appear_replace func will replace and element with id="element_id" with the html snippets. Similarly we have other functions like: appear(), appear_after(), apperar_before, insert(), insert_before() ... etc. The complete list of functions can be found here http://zotonic.com/edoc/core/z_render.html

