#Redirection
There are 2 kinds of directions that can done, one through pages and other through controllers.
##Redirection in pages
### automatic redirection
    {% wire action={redirect location="/location"} %}
### redirection using button
    {% button text="home" action={redirect location="/"} %}

redirect back in history

    {% button text="Back" action={redirect back} %}

##Redirection in controller
In order to redirect through a controller one can return the following:

     z_render:wire({redirect, [{location, "/location"}]}, Context)


#Using z_render to render template
`z_render` module is used to render a template a template and in the process of doing so one can do various things. Here we will see a few fuctions : 

    z_render:appear_replace("element_id", "<h1 align='center'> Return Value !</h1>", Context)

appear_replace func will replace and element with id="element_id" with the html snippets. Similarly we have other functions like: `appear()`, `appear_after()`, `apperar_before()`, `insert()`, `insert_before()` ... etc. The complete list of functions can be found here http://zotonic.com/edoc/core/z_render.html

#Using z_context
`z_context` modules gives api functions to interact with the context. We dicuss a few useful functions here.
##Form fields
Once a form is submitted it is handled by a controller where we can extract the submitted form fields from the Context in the following way:

    FormFields = z_context:get_q_all(Context)

to get single field : `Value = z_context:get_q("key", Context)`

#Dispatch rules
Dispatch rules are used to access pages. Following is the format of writing a dispatch rule :
 
    {rule_name, ["rule_address"], controller_*, [{some_option,value}]}

Lets look at the obove step by step:
- rule_name : this is name of the dispatch rule which can used to refer to the rule in place like `{% url rule_name %}`
- rule_address : this is the url that will used to access the page.
- controller_* : this is the controller that will handle the page. One can write custom controller to handle the page or use the inbuilt controllers like `controller_page` `controller_template` `controller_signup` etc. **Note** : If any form submition is made on a page with undefined delegate then the controller used to handle the form submition will be the controller that handled the page.
- [{some_option, value}] : list of options that will be for the dispach rule. One can specify the template to be used eg `{template, "mypage.tpl"}`.