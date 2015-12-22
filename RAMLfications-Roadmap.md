# RAMLfications Roadmaps

Want to know what's going on? Want to help out? Please dive in! 

### Dev resources

* "Agile" [task board][taskboard] - see what's being worked on actively, the progress of such tasks, and anything that's available to be picked up and worked on
* [Contributors' guidelines](https://ramlfications.readthedocs.org/en/latest/contributing.html) - how to contribute to RAMLfications as well as what the labels on issues and the [task board][taskboard] mean.

### Upcoming Versions

* [v0.1.9](#ramlfications-v019-roadmap)
* [v0.2.0](#ramlfications-v020-roadmap)
* [v0.2.x](#ramlfications-v02x-roadmap)

For any issues that are not assigned to one of the above versions, one can assume they will be a part of future releases. Of course, feel free to argue (on the issue themselves) to get them into one of the above releases :).


## RAMLfications v0.1.9 Roadmap

**Timeline:** ? Need to finish spec'ing out [RAML v1.0 Roadmap][v1.0roadmap]


### Issues to fix

[Milestone View](https://github.com/spotify/ramlfications/issues?q=is%3Aopen+is%3Aissue+milestone%3A%220.1.9+release%22)

* [Issue 23][23] & [Issue 47][47]: Resource type inheritance
* [Issue 37][37]: Preserve order of URI parameters
* [Issue 56][56]: URI parameters missing if not listed in `uriParameters` property
* [Issue 60][60]: RAML version supported in `ramlfications` (documentation)
* [Issue 68][68]: Document the ability to not validate RAML file when parsing

### PRs to review

* [PR 52][52]: Add class Node List
* [PR 55][55]: Fix how args are passed into pytest in setup.py
* [PR 57][57]: Rework URI params trait spec/tests
* [PR 65][65]: Raise descriptive LoadRAMLError when invalid JSON data is loaded


## RAMLfications v0.2.0 Roadmap

Timeline: ? Need to finish spec'ing out [RAML v1.0 Roadmap][v1.0roadmap]

### Issues to fix

[Milestone view](https://github.com/spotify/ramlfications/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+milestone%3A%220.2.0+release%22+)
* [Issue 14][14]: Top level schemas are not resolved when assigned to resources
* [Issue 43][43]: Support optional properties in resource types (not just methods) and traits
* [Issue 51][51]: Errors aren't collected for multiple of the same item being validated (e.g. multiple protocols)

### Features

* [Issue 2][2]: Parsing & filling in of ``<< parameters >>`` into individual resources
* [Issue 3][3]: Handle `!pluralize` and `!singularize` functions to ``<< parameters >>``
* [Issue 54][54]: Support for RAML spec version 1.0 - see [RAML v1.0 Roadmap][v1.0roadmap] for more detail

## RAMLfications v0.2.x Roadmap

Basically all outstanding issues that haven't been slated for v0.1.9 or v0.2.0:

### Issues

* [Issue 49][49] - Tree prints out multiple of the same endpoint when verbose = 0
* [Issue 50][50] - with `tree`, nested resources still contain parent path as opposed to the shell `tree` command
* [Issue 51][51] - Errors aren't collected for multiple items being validated 

### Features

* [Issue 5][5] - Construct RAML via Python objects then `dump`/`dumps` them to file/string output
* [Issue 15][15] - Return json & lxml schema objects rather than Python objects

### Other
* Outstanding question/discussion: [Issue 67][67] - Should ResourceNodes include methods?

[47]: https://github.com/spotify/ramlfications/issues/47
[60]: https://github.com/spotify/ramlfications/issues/60
[49]: https://github.com/spotify/ramlfications/issues/49
[67]: https://github.com/spotify/ramlfications/issues/67
[68]: https://github.com/spotify/ramlfications/issues/68
[5]: https://github.com/spotify/ramlfications/issues/5
[15]: https://github.com/spotify/ramlfications/issues/15
[50]: https://github.com/spotify/ramlfications/issues/50
[14]: https://github.com/spotify/ramlfications/issues/14
[3]: https://github.com/spotify/ramlfications/issues/3
[2]: https://github.com/spotify/ramlfications/issues/2
[23]: https://github.com/spotify/ramlfications/issues/23
[37]: https://github.com/spotify/ramlfications/issues/37
[43]: https://github.com/spotify/ramlfications/issues/43
[51]: https://github.com/spotify/ramlfications/issues/51
[56]: https://github.com/spotify/ramlfications/issues/56
[52]: https://github.com/spotify/ramlfications/pull/52
[55]: https://github.com/spotify/ramlfications/pull/55
[57]: https://github.com/spotify/ramlfications/pull/57
[65]: https://github.com/spotify/ramlfications/pull/65
[54]: https://github.com/spotify/ramlfications/issues/54
[taskboard]: https://waffle.io/spotify/ramlfications
[v1.0roadmap]: https://github.com/spotify/ramlfications/wiki/RAML-v1.0-Roadmap

