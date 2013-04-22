Proposal for adding a file services API. See also issue #550.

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

