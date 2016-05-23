# RAMLfications Roadmaps

Want to know what's going on? Want to help out? Please dive in! 

### Dev resources

* "Agile" [task board][taskboard] - see what's being worked on actively, the progress of such tasks, and anything that's available to be picked up and worked on
* [Contributors' guidelines](https://ramlfications.readthedocs.org/en/latest/contributing.html) - how to contribute to RAMLfications as well as what the labels on issues and the [task board][taskboard] mean.

### Upcoming Versions

* ~~[v0.1.9](https://github.com/spotify/ramlfications/wiki/RAMLfications-v0.1.9-Roadmap)~~ released!
* [v0.2.0](#ramlfications-v020-roadmap)
* [v0.2.x](#ramlfications-v02x-roadmap)

For any issues that are not assigned to one of the above versions, one can assume they will be a part of future releases. Of course, feel free to argue (on the issue themselves) to get them into one of the above releases :).


## RAMLfications v0.2.0 Roadmap

Timeline: Release date goal: ~~12/27/2015 (super optimistic!)~~ 2/21/2016 (probably still super optimistic!)

### Issues to fix

[Milestone view](https://github.com/spotify/ramlfications/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+milestone%3A%220.2.0+release%22+)

* [ ] [Issue 14][14]: Top level schemas are not resolved when assigned to resources
* [ ] [Issue 43][43]: Support optional properties in resource types (not just methods) and traits
* [ ] [Issue 51][51]: Errors aren't collected for multiple of the same item being validated (e.g. multiple protocols)
* [x] Fix "preserve URI parameter order" that I b0rk3d with the reorg of parsing logic on the new [branch](https://github.com/spotify/ramlfications/tree/v0.2.0-dev)
* [x] Fix "URI parameters missing if not listed in `uriParameters` property" that I b0rk3d with the reorg of parsing logic on the new [branch](https://github.com/spotify/ramlfications/tree/v0.2.0-dev)

### Features

* [x] [Issue 2][2]: Parsing & filling in of ``<< parameters >>`` into individual resources
* [x] [Issue 3][3]: Handle `!pluralize` and `!singularize` functions to ``<< parameters >>``
* [ ] **[DOING]** [Issue 54][54]: Support for RAML spec version 1.0 - see [RAML v1.0 Roadmap][v1.0roadmap] for more detail
* [ ] **[DOING]** [PR 52][52]: Add class Node List
* [ ] [PR 65][65]: Raise descriptive LoadRAMLError when invalid JSON data is loaded

### Cleanup

This is from the [object-oriented reorganization of parsing](https://github.com/spotify/ramlfications/pull/102):

* Tests to fix:
    * [ ] `v020tests/integration/test_github.py`
    * [ ] `v020tests/integration/test_twitter.py`
    * [ ] `v020tests/unit/test_main.py::test_tree_invalid` - this also hangs on my system, but will continue once sent an interuption signal. Must investigate.
    * [ ] `v020tests/unit/test_nodelist.py::test_nodelist_ramlfications_integration`
    * [ ] `v020tests/unit/test_validate.py`
    * [ ] `v020tests/unit/parser/test_parser.py`

* Unit tests to write:
    * [ ] `ramlfications/utils/__init__.py`
    * [ ] `ramlfications/utils/_decorators.py`
    * [ ] `ramlfications/utils/common.py`
    * [ ] `ramlfications/utils/parameter.py`
    * [ ] `ramlfications/utils/parser.py`
    * [ ] `ramlfications/parser/__init__.py`
    * [ ] `ramlfications/parser/base.py`
    * [ ] `ramlfications/parser/mixins.py`
    * [ ] `ramlfications/parser/parameters.py`
    * [ ] `ramlfications/parser/types.py`

## RAMLfications v0.2.x Roadmap

Basically all outstanding issues that haven't been slated for v0.1.9 or v0.2.0:

### Issues

* [ ] [Issue 49][49] - Tree prints out multiple of the same endpoint when verbose = 0
* [ ] [Issue 50][50] - with `tree`, nested resources still contain parent path as opposed to the shell `tree` command

### Features

* [ ] [Issue 5][5] - Construct RAML via Python objects then `dump`/`dumps` them to file/string output
* [ ] [Issue 15][15] - Return json & lxml schema objects rather than Python objects

### Other
* [ ] Outstanding question/discussion: [Issue 67][67] - Should ResourceNodes include methods?




[47]: https://github.com/spotify/ramlfications/issues/47
[49]: https://github.com/spotify/ramlfications/issues/49
[67]: https://github.com/spotify/ramlfications/issues/67

[5]: https://github.com/spotify/ramlfications/issues/5
[15]: https://github.com/spotify/ramlfications/issues/15
[50]: https://github.com/spotify/ramlfications/issues/50
[14]: https://github.com/spotify/ramlfications/issues/14
[3]: https://github.com/spotify/ramlfications/issues/3
[2]: https://github.com/spotify/ramlfications/issues/2
[43]: https://github.com/spotify/ramlfications/issues/43
[51]: https://github.com/spotify/ramlfications/issues/51
[52]: https://github.com/spotify/ramlfications/pull/52

[65]: https://github.com/spotify/ramlfications/pull/65
[54]: https://github.com/spotify/ramlfications/issues/54
[taskboard]: https://waffle.io/spotify/ramlfications
[v1.0roadmap]: https://github.com/spotify/ramlfications/wiki/RAML-v1.0-Roadmap

