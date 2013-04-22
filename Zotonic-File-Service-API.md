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

## Goal

Be able to:

 * store uploaded files on external services (use less local disk space)
 * couple files on external service to local files and resources

## Storing uploaded files

Uploaded mages can take a huge amount of space for a web site.
Most of the originals are *cold*, almost never accessed.
Only a small percentage is hot and needs to be readily available.

Proposal is to make an API with the following possibilities:

 * ``{file_store, Type, Filename}`` returns ``ok``
 * ``{file_list, Type, Directory}`` returns ``{ok, [Filename]}``
 * ``{file_fetch, Type, Directory}`` returns ``{ok, Filename}``
 * ``{file_stream, Type, Directory}`` returns ``{ok, Pid}``
 * ``{file_delete, Type, Directory}`` returns ``ok``

Where ``Type`` could be

 * ``archive``
 * ``preview``
 * ``other``

There needs to be two separate processes:

 * Caching system for keeping often requested files local and readily accessible
 * Modules to interface with the external APIs

The caching system should sit between the storage modules and the requestor.
 

## Couple external files to local files and resources

### Bulk upload

Basic idea here is to allow upload of images, pdfs, texts, etc. via the file interface of DropBox or a similar service.

Scenario:

 1. Connect the Zotonic site to the external service
 2. A directory "www.mysite.com" will appear on the external service
 3. Inside this directory there will be a directory "dropbox"
 4. Copy files to the dropbox directory
 5. Zotonic will see the uploaded files, copies them, creates resources and removes them from the dropbox dir

### Editing texts, update files

 1. Connect the Zotonic site to the external service
 2. A directory "www.mysite.com" will appear on the external service
 3. Inside this directory there will be a directory "resources"
 4. On the web site, mark a resource as editable via the external service
 5. On the external service a file appears, holding the markdown text of the resource
 6. Any changes to this file will be synced to the resource, and vice versa.

Optionally we could make a directory containing:

 * The resource text
 * The file associated with the resource
 * Attached images/files
 * List of connections (could be directory with soft links?)

### Create a text via the service

 1. Connect the Zotonic site to the external service
 2. A directory "www.mysite.com" will appear on the external service
 3. Inside this directory there will be a directory "resources"
 4. Make an uniquely named markdown file, this holds the full resource text
 5. Zotonic will see this file and creates the associated resource
 6. Any changes to this file will be synced to the resource, and vice versa.

Optionally we could use a directory (see the section above).
