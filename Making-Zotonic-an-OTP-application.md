Due to historical reasons and the runtime-flexibility of Zotonic it uses a custom build system and directory layout.

This prevents Zotonic to be included as any other OTP application. Which also makes it harder to use on other projects and in combination with the Elixir tooling.

In this document we propose a way to make Zotonic more OTP-compatible.

## Proposal

The idea is to split the problem in two independent parts:

 1. Zotonic core and its dependencies
 2. User added sites and modules

We can make Zotonic *Core* OTP compatible whilst maintaining compatible with non-OTP sites en modules.

### Steps to make Zotonic *Core* OTP compatible

1. Move different parts of the *src* tree to their own applications in a `apps` directory.
2. Move all modules to their own application in *apps*
3. Move `zotonic_status` and `testsandbox` from priv to their own application in *apps*
4. Modify the build system and module scanners.

General structure of a module in *apps*:

```
/apps/mod_example/
      src/mod_example.erl
      src/filter_example.erl
      src/service_example_foobar.erl
      src/scomp_example.erl
      src/...
      priv/templates/...
      priv/translations/...
      priv/lib/...
      doc/...
```

A `rebar.config` file is optional.

A site should have a similar layout, though we need to remove the *site-specific* modules, as such nesting is not allowed. I propose to remove this site-specific module feature.
