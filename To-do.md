### In Progress

* "Unzip and run" Windows builds that don't require any environment variables to be set

* Add basic path manipulation functions into the `(geda os)` module of the Scheme API.

* Remove dead/bitrotten tools and tools better maintained as separate packages



### Stalled

* Customise *lepton-schematic* pop-up menu(s)

* Run-time menus via Scheme

* **Configuration system migration.**  There is infrastructure in *liblepton* and the *lepton-cli* tool for configuring
  the suite without relying on executing Scheme scripts.  Most, if not
  all, configuration variables should be ported over to use it.  There
  are two main benefits to doing this: 1) it avoids the necessity of
  executing code of unknown provenance when loading projects provided
  by untrusted sources, and 2) it makes it much easier for other
  tools to access gEDA data and configuration.


### Not Started

Easy jobs are marked with a :gem:!

* :gem: Ensure *lepton-netlist* backends, *lepton-schematic* plugins etc. emit log messages using `log!`

* :gem: Better user experience for bill-of-materials generation


* Groups

* Attributes of groups

* Extensible hierarchy refdes mangling

* :gem: Smaller number of localised strings

* :gem: Indent all source code according to coding standard and make CI build check indentation is correct

* :gem: Fix all Doxygen warnings and make CI build fail if Doxygen produces warnings

* :gem: Fix all build warnings and do CI builds with `-Werror`

* Component and net tagging user interface

* Gridless component placement and connection (with cues for snapping things in line with each other)

* Attributes which aren't text objects

* Better *lepton-schematic* log window/interface

* New website

* Regular builds

  - Fedora (RPM repository)
  - Ubuntu (PPA) - gareth8118
  - Windows (zip files)
  - Source code (.tar.gz)

* Port documentation to Sphinx

* **Typed signal support.**  For many designs, it is useful to consider several individual wires
  on the board level as a single signal for the purpose of high-level
  circuit design (for example, a differential pair, or a data and
  address bus).  Currently, *lepton-schematic* etc. only support individual wires
  (the buses are purely graphical).  Introducing the idea of signal
  types either atomic or composite) would make it much easier to draw
  and interpret complex hierarchical designs.

* Text boxes

* Project libraries

* Generalized libraries

* Versioned libraries

* Mouse bindings via Scheme

* Extensible *lepton-schematic* state machine

* Scheme netlister

* Multithreaded *lepton-schematic* (non-blocking UI)

* DBUS interface for *lepton-schematic*

* Better support for multipage schematics in *lepton-schematic*

* Make *lepton-schematic* project-oriented

* Attribute editing spreadsheet in *lepton-schematic* (replacing *lepton-attrib*)

* Port *liblepton* to GObject

* Arbitrarily large schematics

* Configuration & settings UI in *lepton-schematic*

* Strict attributes

* Attribute override and inheritance

* Subcircuit instance editing in *lepton-schematic*

* Symbol editing UI

* Symbol auto-translation (i.e. setting the symbol origin)

* Improved *liblepton* file loader that can detect loops

* Better handling of missing files

* Run-time plugins

* DRC in *lepton-schematic*

* :gem: **Easier-to-customize colour maps.** Use a static file format (probably another GKeyFile), and look for files in sensible places (i.e. some XDG subdirectory).  Since colour mapping is part of rendering, add colour map support in *libleptonrenderer*.

* Compile Scheme before installation ([Automake fragment](http://git.savannah.gnu.org/cgit/guile.git/tree/am/guilec))


### Done

* [Specify a *lepton-netlist* backend by path to a `.scm` file (for PCB's "import schematic" feature)](https://github.com/lepton-eda/lepton-eda/pull/426)

* [Update gettext version and get `desktop-i18n` working again](https://github.com/peter-b/geda-gaf/pull/31)

* [Log rotation](https://github.com/peter-b/geda-gaf/pull/30) - stop thousands of log files piling up

* [Load configuration & data files from XDG directories](https://github.com/peter-b/geda-gaf/commit/8ce8ac980dbd340bda0d6794ad8912ee06cc50bd)

* Self-contained commands in gschem

* Get rid of libdmalloc stuff

* [Logging from Scheme API to same mechanisms as C code](https://github.com/peter-b/geda-gaf/pull/34)

* Make sure localised strings have re-orderable substitutions where possible ([#56](https://github.com/lepton-eda/lepton-eda/pull/56))

* Remove trailing newlines from log messages ([#59](https://github.com/lepton-eda/lepton-eda/pull/59))

* Make `contrib` directory optionally built ([#73](https://github.com/lepton-eda/lepton-eda/pull/73))
