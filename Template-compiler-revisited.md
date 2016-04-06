# New template compiler

Goal: reduce memory consumption when running multiple sites, quicker recompile if templates are changed. Without sacrificing rendering performance more than 5-10%

* Share similar templates between sites - greatly reducing memory use
* Lookup ets table mapping name+site to hash, hash is the module name (calculated from the parsed text, after translation lookups, before compiling to form)
* Template lookup should also return extended/overridden template name (for inherit and finding render function)
* Function per block f(Args, BlockFuns, Context)
* Compile a file to one module with block functions and a render function.
* Every modules also adds a function returning the defined blocks for lookup of block functions.
* Every module has a function to return the next extended/overridden template.
* Args is a map, dict or proplist (runtime lookup functions)
* Calling a block function prepends the call Args to the existing Args
* A render/block function is a list of parts, parts can be expressions, function calls or static binaries
* Periodic garbage collection of compiled modules by purging modules with unused hashes


If template T1 extends template Tbase
Tbase has blocks A and B
T1 has block A
To render T1 we lookup the compiled module of T1 and call T1Hash:render with an empty block lookup.
The T1 render function looks up the compiled module for Tbase and calls TbaseHash:render with block lookup  {A, T1Hash}
Tbase appends its blocks to the block lookup.
Looking up block A gives then modules T1Hash,TbaseHash
To render block A we lookup A and then call the block render function.

The render function is defined as: Module:render(Args, Blocks, Context)
Where Module is the atom representing the hash of the module parsing.
To know the correct hash we do an ets lookup mapping the template name and site to the compiled hash.

## Note about module names and atoms

Just assigning hashes to atoms might give a problem with consuming the available atom space.
This because every module will consume an atom for every variation.
An option can be to use module names from a sequence and reuse any purged names.
We could then use an extra indirection, mapping the module hash to a predefined module.
If we ensure that any module name can't be reused for a certain amount of time (say a day) the we can be quite sure that running renderings are not referring to purged and replaced modules.

*For now we just enlarge the atom space and postpone this problem.*

##  Memory pressure

An option is to save compiled modules to file using their hash. If a module is purged and needs to be reloaded then we can read the binary from file and run from there. This could be done automatically by the Erlang code loader, if the cache dir is in the code lookup path.
As code compilation is quite expensive, this will be of help on cold restarts (parsing the templates is relatively quick).


## Note for static files
Static library files could also be shared between sites, maybe also lookup via ets table?
As many sites with same static files would reuse the same files.
All file entries could be shared between sites, use a mapping from requested filename to complete path. The process for the file entry can then be shared between sites.
