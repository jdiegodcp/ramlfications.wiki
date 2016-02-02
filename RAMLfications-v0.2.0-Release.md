# RAMLfications v0.2.0 Release

### LAST UPDATED: February 2, 2016 <p>
**CAUTION**: roadmap is currently being worked on & spec'ed out.<p>
**NOTE**: The [v0.2.0-dev](https://github.com/spotify/ramlfications/tree/v0.2.0-dev) branch has been created for the `ramlfications` v0.2.0 release.

All the tasks related to v0.2.0 release, including adding [RAML v1.0 specification][ramlv10] support to `ramlfications`.

## Scoping TODOs

* [ ] Security Scheme Settings
* [ ] What to validate for Data Types
* [ ] Related issues for:
    * [ ] Overlays
    * [ ] Extensions
    * [ ] Named Examples
* [ ] Expected API behavior for Annotations
* [ ] Merge rules for Overlays & Extensions
* [ ] Breaking changes


## Features, Additions, and Bugs

#### Issues

* [ ] [Issue 14](https://github.com/spotify/ramlfications/issues/14): Top level schemas are not resolved when assigned to resources
* [ ] [Issue 43](https://github.com/spotify/ramlfications/issues/43): Support optional properties in resource types (not just methods) and traits
* [ ] [Issue 51](https://github.com/spotify/ramlfications/issues/51): Errors aren't collected for multiple of the same item being validated (e.g. multiple protocols)
* [x] **[\[DONE\]](https://github.com/spotify/ramlfications/pull/82)** I b0rk3d preserving URI order & creating undeclared URI parameters when cleaning up the parsing logic. :open_mouth:
* [ ] Cleaning up/reorganize testing - it's a bit of a brittle mess.

#### Features

* [x] [Issue 2](https://github.com/spotify/ramlfications/issues/2): Parsing & filling in of `<< parameters >>` into individual resources
* [x] [Issue 3](https://github.com/spotify/ramlfications/issues/3): Handle `!pluralize` and `!singularize` functions to `<< parameters >>`
* [ ] Add support for Python 3.5, pypy 2.6, pypy 4.0, pypy3 2.4
* [ ] Add warnings for dropping Python 2.6 support (eventually...perhaps for 0.3.0)

#### RAML Specification update to 1.0
* [ ] **[\[DOING\]](https://github.com/spotify/ramlfications/pull/80)** [Data Types](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Data-Types) - being worked on by [tardyp](https://github.com/tardyp) (thank you!)
* [ ] [Annotations](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Annotations)
* [ ] [Libraries](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Libraries)
* [ ] [Overlays](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Overlays)
* [ ] [Extensions](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Extensions)
* [ ] [Named Examples](https://github.com/spotify/ramlfications/wiki/RAML-v1.0:-Named-Examples)

## Breaking Changes

**INCOMPLETE**

* Dropping of `resource_type.optional` - it was reference to if a method in a Resource Type was optional, denoted by `?`. But all (most?) properties can be denoted as optional. Still thinking how best to illustrate in the API when a property is optional.

[ramlv10]: http://docs.raml.org/specs/1.0/