Due to historical reasons and the runtime-flexibility of Zotonic it uses a custom build system and directory layout.

This prevents Zotonic to be included as any other OTP application. Which also makes it harder to use on other projects and in combination with the Elixir tooling.

In this document we propose a way to make Zotonic more OTP-compatible.

## Proposal

The idea is to split the problem in two independent parts:

 1. Zotonic core and its dependencies
 2. User added sites and modules

We can make Zotonic *Core* OTP compatible whilst maintaining compatibility with non-OTP sites en modules.

### Steps to make Zotonic *Core* OTP compatible

**Update #1:** after discussion with @t_sloughter https://twitter.com/t_sloughter/status/867044339217596418 it turns out that `apps` directories are not allowed in dependencies. So the solution below won’t work for making Zotonic a *normal* OTP application

**Update #2:** https://github.com/erlang/rebar3/issues/1478 shows that there are real problems inside rebar3 regarding mixing dependencies and `apps` directories

1. Move different parts of the *src* tree to their own applications in a `apps` directory.
2. Move all modules to their own application in `apps`
3. Move `zotonic_status` and `testsandbox` from `priv` to their own application in `apps`
4. Update the build system and module scanners.

General structure of a module in `apps`:

```
/apps/mod_example/
      rebar.config
      src/mod_example.erl
      src/filters/filter_example.erl
      src/services/service_example_foobar.erl
      src/scomps/scomp_example.erl
      src/controllers/controller_example.erl
      src/...
      priv/templates/...
      priv/translations/...
      priv/lib/...
      priv/dispatch/...
      doc/...
```

_Idea (maas)_ maybe it is even better to combine some of the modules into a logical app.

```
/apps/admin/
    rebar.config
    mod_admin
    mod_admin_category
    ...
/apps/core
    rebar.config
    mod_base
    mod_base_site
    mod_bootstrap
    mod_ssl
    mod_translation
    mod_search
    mod_rest
    ...
```


### Sites

A site should have a similar layout as a module, though we need:

 * decide where to put the site's configuration (which is hand-edited) ???
 * remove the *site-specific* modules from the standard sites, as nesting apps inside apps is not allowed with rebar3 (though deps with apps inside them seem to be allowed, so other sites can have them)
 * find a way to distinguish a site from a module or other OTP application (presence of the site configuration file or differences in the rebar.config file?)

### Uploaded files and other dynamic data

The site’s files (and other dynamic data like SSL certificates) should go either to a `data` directory in the site or to some other (configured) directory outside the site app and zotonic src tree/release.

### Zotonic extensions

An extension can become a normal OTP application, which will be started together with Zotonic.
Zotonic can ensure that any extension is started.

Similarly modules and sites can have now a supervisors.
These will be started by OTP or Zotonic. They are independent of the site-supervisor or module-supervisors controlled by Zotonic.

We should add special system wide state to check and/or await the startup of a site or module.

## Skel & rebar3 templates

I propose to add rebar3 templates for the current *skeletons* and for generating new zotonic-modules.


## Directory for sites & modules

Sites and modules could be placed in the `_checkouts` directory, if they are OTP compatible.

For OTP-compatible sites and modules we can remove the distinction between sites and modules, as they are both OTP applications (or libraries).

For current sites and modules we can keep the `user/modules` and `user/sites` directories.