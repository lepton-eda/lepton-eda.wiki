This is a rough roadmap of objectives for gschem development.

### Short term

These should be done ASAP!

* [ ] remove everything other than gschem, gattrib, gnetlist, gsch2pcb, and gaf out of the package

* [ ] don't create or install any static libraries

* [ ] provide a reliable, regular, official Windows build

* [ ] make sure all actions in the default configuration have icons wherever they appear

* [x] require all contributions to pass code review and integration tests

### Longer term

These should be the next highest priority.

* [ ] add concept of a "project" or "design"

* [ ] plugin system that enables easy installation, removal, enabling and disabling of plugins

* [ ] combine all tools into a single binary

* [ ] port to GTK+ 3.x

* [ ] fix the symbol, source, resource, etc. library system

* [ ] move all documentation in to the git repository, using Sphinx to build them

* [ ] make documentation translatable

* [ ] make it easy to contribute to translations and ensure quality of translatable strings