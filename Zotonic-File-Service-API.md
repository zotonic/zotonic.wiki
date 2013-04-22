Intro
=====

This page is for working out the details of a new File Service API for Zotonic.

The purpose of the API is to abstract away the specifics of the actual file service implementation, so we can provide a common API for other parts of zotonic to use regardless of which backing service is actually being used.

With the API in place, new file services may be provided to zotonic applications merely by enabling a file service module that translates the zotonic file service API to that of the actual service used.

[Issue #550](https://github.com/zotonic/zotonic/issues/550) would have use for this API.

Available file services that we would like to support:
- Dropbox
- Amazon S3
- Google Drive

... feel free to add to this list.


Overview
========

The *file service API* (FS-API) shall rely on [notifications](http://zotonic.com/docs/latest/manuals/notification.html). This is the same way as the ACL API is done, as well as many other parts of zotonic.

We need to specify the notifications used in the FS-API that implementing modules should support, as well as the functions that a core module should export to act as a bridge between the API client and these notifications.

API
===

Propose to name the core module for the FS-API, ``z_fs``, exporting the client side of the API.

Client API Functions
--------------------

... TBD


API Notifications
-----------------

... TBD

