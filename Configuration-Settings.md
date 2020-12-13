## Introduction

This document describes the [Lepton EDA](https://github.com/lepton-eda/lepton-eda)
suite configuration system.
<br />
<br />
Currently, there are two types of configuration files:
  1. Traditionally, Lepton EDA and gEDA settings were stored as Scheme source code
files, and some of them are still in use: `gafrc` and `gschemrc`
([see below](#user-content-legacy-configuration-files-still-in-use)).
The work is underway to convert them to the new configuration system.
  2. New settings are stored in `*.conf` ini-like text files and can be accessed
using the `lepton-cli config` command.

**Important:**<br />
Starting with Lepton EDA release
[1.9.10](https://github.com/lepton-eda/lepton-eda/releases/tag/1.9.10-20200319):
- Most of the *gafrc* and *gschemrc* options are
[deprecated](Deprecated-Settings#user-content-deprecated-settings)
and replaced with new configuration parameters.
For remaining options see the
[Legacy configuration files still in use](#user-content-legacy-configuration-files-still-in-use)
section below.
- All the
[*gnetlistrc* options](https://github.com/graahnul-grom/lepton-eda/wiki/Deprecated-Settings#user-content-deprecated-gnetlistrc)
are deprecated. Please stop using this legacy configuration file.
- Legacy names for `*.conf` configuration files are no longer
used: instead of `geda.conf`, `geda-user.conf` and `geda-system.conf`,
configuration files are named `lepton.conf`, `lepton-user.conf` and
`lepton-system.conf`, respectively.
The [lepton-upcfg(1)](https://graahnul-grom.github.io/ref-man/lepton-upcfg.html)
utility can upgrade your settings stored in `geda*.conf` files.
- The directory for user configuration files is `$XDG_CONFIG_HOME/lepton-eda/`
(usually, `~/.config/lepton-eda/`).
- The directory `~/.gEDA/` is not used anymore.

**Note:** Recently added options and groups of options may be marked with
**[ release ]**, designating their introduction in the specified Lepton EDA
*release*, for example: **[ 1.9.10 ]** => available since Lepton EDA 1.9.10.



## Table of contents
* [Resources](#user-content-resources)
* [Legacy configuration files still in use](#user-content-legacy-configuration-files-still-in-use)
* [Overview of the new configuration system](#user-content-overview-of-the-new-configuration-system)
* [Configuration settings for tools in the Lepton EDA suite](#user-content-configuration-settings-for-tools-in-the-lepton-eda-suite)
  * [lepton-schematic](#user-content-1-lepton-schematic)
    * [[schematic.gui]](#user-content-schematic.gui)
    * [[schematic.tabs]](#user-content-schematic.tabs)
    * [[schematic.status-bar]](#user-content-schematic.status-bar)
    * [[schematic.undo]](#user-content-schematic.undo)
    * [[schematic.log-window]](#user-content-schematic.log-window)
    * [[schematic.macro-widget]](#user-content-schematic.macro-widget)
    * [[gschem]](#user-content-gschem) ([schematic] **[ 1.9.10 ]**)
    * [[gschem.library]](#user-content-gschem.library) ([schematic.library] **[ 1.9.10 ]**)
    * [[gschem.printing]](#user-content-gschem.printing) ([schematic.printing] **[ 1.9.10 ]**)
    * [[schematic]](#user-content-schematic)
    * [[schematic.backup]](#user-content-schematic.backup)
    * [[schematic.attrib]](#user-content-schematic.attrib) (former `gafrc` options)
  * [lepton-netlist](#user-content-2-lepton-netlist)
    * [[gnetlist]](#user-content-gnetlist) ([netlist] **[ 1.9.10 ]**)
    * [[gnetlist.hierarchy]](#user-content-gnetlist.hierarchy) ([netlist.hierarchy] **[ 1.9.10 ]**)
  * [lepton-cli](#user-content-3-lepton-cli)
    * [[export]](#user-content-export)
* [Deprecated settings](Deprecated-Settings#user-content-deprecated-settings)
    * [gafrc](Deprecated-Settings#user-content-deprecated-gafrc)
    * [gnetlistrc](Deprecated-Settings#user-content-deprecated-gnetlistrc)
    * [gschemrc](Deprecated-Settings#user-content-deprecated-gschemrc)
* [Obsolete settings](Obsolete-Settings)
    * [gafrc](Obsolete-Settings#user-content-obsolete-gafrc-file-options)
    * [gnetlistrc](Obsolete-Settings#user-content-obsolete-gnetlistrc-file-options)
    * [gschemrc](Obsolete-Settings#user-content-obsolete-gschemrc-file-options)



## Resources

#### Documentation
* lepton-cli [man page](https://graahnul-grom.github.io/ref-man/lepton-cli.html)
* lepton-upcfg [man page](https://graahnul-grom.github.io/ref-man/lepton-upcfg.html)
* Configuration system [specification](https://github.com/lepton-eda/lepton-eda/blob/master/docs/specifications/config-api.txt)
* Lepton EDA Scheme [reference manual](https://graahnul-grom.github.io/ref-scheme-api/index.html) - chapter 2.5: [configuration functions](https://graahnul-grom.github.io/ref-scheme-api/Configuration-functions.html)

#### Web pages
* Lepton EDA [home page](https://github.com/lepton-eda/lepton-eda)
* gitter.im [chat room](https://gitter.im/Lepton-EDA/Lobby): get in touch with Lepton EDA users and developers
* gEDA [mailing lists](http://wiki.geda-project.org/geda:mailinglists)
* gEDA [wiki](http://wiki.geda-project.org)
* dmn's [documentation, links and resources for Lepton EDA users and developers](https://graahnul-grom.github.io/) page

#### Utilities
* GUI configuration utility:
[lepton-conf](https://github.com/graahnul-grom/lepton-conf)
([home page](https://graahnul-grom.github.io/lepton-conf)).
`lepton-conf` has the ability to work with either legacy (`geda*.conf`)
or new (`lepton*.conf`) configuration files, which could be helpful in
settings upgrade process.

#### Other resources (outdated, but may be useful)
* gaf (lepton-cli's old name) [wiki page](http://wiki.geda-project.org/geda:gaf_utility)
* gschem [user guide](http://wiki.geda-project.org/geda:gschem_ug) - [configuring gschem](http://wiki.geda-project.org/geda:gschem_ug:config)



## Legacy configuration files still in use

### `gafrc`

Configuration file used by various tools in the Lepton EDA suite.<br />
Files named `gafrc` are read from `~/.config/lepton-eda/`
(user configuration) and from a directory where you run the lepton-eda
tools (configuration for current directory). Expressions in this file
controls the following settings:

- Component and source libraries. *Component libraries* is a list of
  directories where Lepton will search for symbol files (`*.sym`).
  *Source libraries* is a list of directories where Lepton will
  search for *source files* (defined by the `source=` attribute)
  used in hierarchical schematics.
  - `( reset-component-library )`<br />
    Clear the list of component libraries.
  - `( reset-source-library )`<br />
    Clear the list of source libraries.
  - `( component-library PATH NAME )`<br />
    Add the directory `PATH` to the list of component libraries
    giving it a display name `NAME` which will be shown in the
    "Add Component" dialog in `lepton-schematic`, for example:<br />
    `( component-library "/home/dmn/sym" "MySymbols" )`<br />
  - `( component-library-search PATH PREFIX )`<br />
    Add the directory `PATH` recursively with all its sub-directories
    to the list of component libraries. Directories added with this
    command will be shown in the "Add Component" `lepton-schematic`
    dialog prefixed with the string `PREFIX`, for example:<br />
    `( component-library-search "/home/dmn/my-libs" "MyLibs::" )`
  - `( source-library PATH )`<br />
    Add the directory `PATH` to the list of source libraries.
- Color scheme used for exporting/printing by `lepton-cli export`
  and `lepton-schematic`'s `File->Write Image...` (if "Image type"
  is set to PDF) and `File->Print...` main menu commands.
  - `( primitive-load FILE )`<br />
    Load a color scheme from file `FILE`, for example:<br />
    `( primitive-load "/usr/share/lepton-eda/print-colormap-darkbg" )`

### `gschemrc`

Configuration file for `lepton-schematic` schematic editor.<br />
Files named `gschemrc` are read from `~/.config/lepton-eda/`
(user configuration) and from a directory where you run
`lepton-schematic` (configuration for current directory).
Expressions in this file controls the following settings:

- Color scheme used to draw schematics.
  - `( primitive-load FILE )`<br />
    Load a color scheme from file `FILE`, for example:<br />
    `( primitive-load "/usr/share/lepton-eda/gschem-colormap-bw" )`

- Custom keyboard shortcuts.
  - `( global-set-key KEY ACTION )`<br />
    Assign key combination `KEY` to action `ACTION`, for example:<br />
    `( global-set-key "<Control><Shift>N" '&file-new-window )`<br />
    `( global-set-key "A A" '&add-attribute )`<br />
    Other actions and shortcut definitions can be found in the
    [menu.scm](https://github.com/lepton-eda/lepton-eda/blob/1.9.11-20200604/schematic/scheme/conf/schematic/menu.scm)
    and
    [keys.scm](https://github.com/lepton-eda/lepton-eda/blob/1.9.11-20200604/schematic/scheme/conf/schematic/keys.scm)
    files.



## Overview of the new configuration system

Configuration parameters are always evaluated within a *configuration
context*.  Each context is associated with a configuration file
(although the file does not necessarily need to exist).

There are five configuration contexts:

* `DEFAULT`
  * contains default values for configuration settings (read-only)
  * configuration file: none
  * parent context: none

* `SYSTEM`
  * contains system-wide settings
  * configuration file:
    [`lepton-system.conf`](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/lib/lepton-system.conf)
    **[ 1.9.10 ]** (former
    [`geda-system.conf`](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/lib/geda-system.conf)
    )
  * configuration file location: `$PREFIX/share/lepton-eda/`
    (`$PREFIX` is the installation prefix, e.g. `/usr` or `/usr/local`)
  * parent context: `DEFAULT`
  * `lepton-cli config` option to access this context: `--system` (`-s`)

* `USER`
  * contains per-user settings
  * configuration file: `lepton-user.conf` **[ 1.9.10 ]** (former `geda-user.conf`)
  * configuration file location: `$XDG_CONFIG_HOME/lepton-eda/`
    (usually, `~/.config/lepton-eda/`)
  * parent context: `SYSTEM`
  * `lepton-cli config` option to access this context: `--user` (`-u`)

* `PATH`
  * contains per-project (per-directory) settings
  * configuration file: `lepton.conf` **[ 1.9.10 ]** (former `geda.conf`)
  * configuration file location: current directory (or directory specified by `--project`)
  * parent context: `USER`
  * `lepton-cli config` option to access this context: `--project[=PATH]` (`-p`)

* `CACHE`
  * contains program-specific settings (dialog geometry, command history, etc.;
    normally, you do not use it directly)
  * configuration file: `gui.conf`
  * configuration file location: `$XDG_CACHE_HOME/lepton-eda/`
    (usually, `~/.cache/lepton-eda/`)
  * parent context: none
  * `lepton-cli config` option to access this context: `--cache` (`-c`)


*Context inheritance* means that if particular configuration parameter
is not found in current context, the value from the parent context will be used.
And if parameter is set in the child context it will override one set in
the parent context(s).

Configuration file contains `groups` and `key=value` pairs, for example:
```ini
[group]
key=value
```

Lines beginning with a `#` and blank lines are considered comments:
```ini
# This is a comment
```

`lepton-cli` utility with the `config` command is used to
read and write configuration settings:

```
lepton-cli config [OPTION] [GROUP KEY [VALUE]]
```

`OPTION` can be either `--system`, `--user`, `--project[=PATH]`, or `--cache`
to access the `SYSTEM`, `USER`, `PATH` or `CACHE` context, respectively.

For example, to get value of the `font` key from the `schematic.gui`
group in the `USER` configuration context, issue the following command:

```sh
$ lepton-cli config --user "schematic.gui" "font"
```

It will print the result to standard output:

```
OpenGost Type B TT Regular
```

To set that value to `Monospace Regular` for configuration in the current
directory, type:

```sh
$ lepton-cli config --project "schematic.gui" "font" "Monospace Regular"
```



## Configuration settings for tools in the Lepton EDA suite

### 1. lepton-schematic

<a id="schematic.gui"></a>`[schematic.gui]` group:

* `use-docks`
  * type: boolean
  * default value: `false`
  * How to display widgets: as dialogs (`false`) or inside the dock widgets (`true`).

* `use-tabs`
  * type: boolean
  * default value: `true`
  * Whether to use tabbed GUI: display each schematic in its own tab
    within GtkNotebook widget.

* <a id="schematic.gui-font"></a>`font`
  * type: string
  * default value: `""` (empty string)
  * The name of the font to be used to draw text in schematics.
    For example: `font=OpenGost Type B TT Regular`

* `text-sizes`
  * type: list of strings
  * default value: empty list
  * If set, these values will appear in the 'size' combo box of 'add text'
    and 'edit text' dialogs instead of the default ones
    (set in `gschem_toplevel.c`: 8, 9, 10, 11, 12, 14, 16, 18, 20, 22, 24, 26).
    For example: `text-sizes=2;3;4;5;6;8`

* `max-recent-files`
  * type: integer
  * default value: `10`
  * Maximum number of recent files to show in `File->Open Recent` menu.

* `title-show-path`
  * type: boolean
  * default value: `false`
  * Whether to show full file path in the main window's title.

* `restore-window-geometry`
  * type: boolean
  * default value: `true`
  * Whether to restore main window's size and position on startup.

* <a id="draw-grips"></a>`draw-grips` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the editing grips are drawn when selecting objects.

* <a id="toolbars"></a>`toolbars` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the toolbars are visible or not.

* <a id="scrollbars"></a>`scrollbars` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the scrollbars are visible or not.

* <a id="handleboxes"></a>`handleboxes` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the handleboxes for the menu and toolbars are visible or not.

* <a id="zoom-with-pan"></a>`zoom-with-pan` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Sets the zoom functions to pan the display and then zoom.

* <a id="fast-mousepan"></a>`fast-mousepan` **[ 1.9.10 ]**
  * type: boolean
  * default value: `false`
  * Controls if text is drawn properly or if a simplified version (a text
    string bounding box) is drawn during mouse pan. Drawing a simple
    box speeds up mousepan a lot for big schematics.

* <a id="continue-component-place"></a>`continue-component-place` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls the behavior of the "Select Component..." dialog.
    Allows to place multiple instances of a component
    without having to press the "Apply" button each time.

* <a id="file-preview"></a>`file-preview` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the preview area in the File Open/Save As dialog boxes is enabled.

* <a id="enforce-hierarchy"></a>`enforce-hierarchy` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the movement between hierarchy levels of the same
    underlying schematics is allowed or not.
    If this is enabled, then the user cannot (without using the page manager)
    move between hierarchy levels.
    Otherwise, the user sees all the hierarchy levels as being flat.

* <a id="third-button-cancel"></a>`third-button-cancel` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the third mouse button cancels draw actions
    such as placing of a component or drawing of a primitive.

* <a id="warp-cursor"></a>`warp-cursor` **[ 1.9.10 ]**
  * type: boolean
  * default value: `false`
  * Controls if the cursor is warped (moved) when you zoom in and out.

* <a id="force-boundingbox"></a>`force-boundingbox` **[ 1.9.10 ]**
  * type: boolean
  * default value: `false`
  * Controls if the entire bounding box of a symbol is used when figuring out
    which end of the pin is considered the active port.
    This option is for backward compatibility with old schematic file format.

* <a id="net-direction-mode"></a>`net-direction-mode` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Guess the best continuation direction of an L-shape net when adding a net.

* <a id="embed-components"></a>`embed-components` **[ 1.9.10 ]**
  * type: boolean
  * default value: `false`
  * Determines if the newly placed components are embedded in the schematic.

* <a id="netconn-rubberband"></a>`netconn-rubberband` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Maintain net connections when you move a connected component or net.

* <a id="magnetic-net-mode"></a>`magnetic-net-mode` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Whether to mark a possible connection that is close to the current
    cursor position when drawing a net.

* <a id="zoom-gain"></a>`zoom-gain` **[ 1.9.10 ]**
  * type: int
  * default value: 20
  * The percentage size increase/decrease when zooming in/out with the
    mouse wheel. Negative values reverses the direction.

* <a id="mousepan-gain"></a>`mousepan-gain` **[ 1.9.10 ]**
  * type: int
  * default value: 1
  * Controls how much the display pans when using mouse. A larger value
    provides greater pan distance when moving the mouse.

* <a id="keyboardpan-gain"></a>`keyboardpan-gain` **[ 1.9.10 ]**
  * type: int
  * default value: 20
  * Controls how much the display pans when using the keyboard keys.
    A larger value provides greater pan distance.

* <a id="select-slack-pixels"></a>`select-slack-pixels` **[ 1.9.10 ]**
  * type: int
  * default value: 10
  * Controls how many pixels around an object can still be clicked
    as part of that object. A larger value gives greater ease in
    selecting small, or narrow objects.

* <a id="text-size"></a>`text-size` **[ 1.9.10 ]**
  * type: int
  * default value: 10
  * Sets the default text size.

* <a id="snap-size"></a>`snap-size` **[ 2.9.10 ]**
  * type: int
  * default value: 10
  * Sets the default grid spacing.

* <a id="scrollpan-steps"></a>`scrollpan-steps` **[ 1.9.10 ]**
  * type: int
  * default value: 8
  * Controls the number of scroll pan events required to traverse
    the viewed schematic area. Larger numbers mean more scroll steps
    are required to pan across the viewed area and giving finer
    control over positioning.

* <a id="dots-grid-dot-size"></a>`dots-grid-dot-size` **[ 1.9.10 ]**
  * type: int
  * default value: 1
  * Controls the size of the grid dots (in pixels) in the dots grid display.

* <a id="dots-grid-fixed-threshold"></a>`dots-grid-fixed-threshold` **[ 1.9.10 ]**
  * type: int
  * default value: 10
  * Specifies the minimum number of pixels for the grid to be displayed.
    Controls the density of the displayed grid (smaller numbers will
    cause the grid to be drawn denser). This option is only effective
    when the dots-grid-mode is set to "fixed".

* <a id="mesh-grid-display-threshold"></a>`mesh-grid-display-threshold` **[ 1.9.10 ]**
  * type: int
  * default value: 3
  * Specifies the minimum line pitch for the grid to be displayed.
    Controls the maximum density of the displayed grid before the
    minor, then the major grid lines are switched off.

* <a id="action-feedback-mode"></a>`action-feedback-mode` **[ 1.9.10 ]**
  * type: string
  * default value: `outline`
  * values: `outline`, `boundingbox`
  * Sets the default action feedback mode for copy, move, and component place
    operations.
    When set to "boundingbox", just a box surrounding objects
    is drawn, which is much faster. It may help with slow hardware.

* <a id="text-caps-style"></a>`text-caps-style` **[ 1.9.10 ]**
  * type: string
  * default value: `both`
  * values: `both`, `lower`, `upper`
  * Sets the default caps style used for the input of text.

* <a id="middle-button"></a>`middle-button` **[ 1.9.10 ]**
  * type: string
  * default value: `mousepan`
  * values: `mousepan`, `popup`, `action`, `stroke`, `repeat`
  * Controls what the middle mouse button does:
    * `mousepan`: mouse panning
    * `popup`: display the popup menu
    * `action`: perform an action on a single object
    * `stroke`: draw strokes
    * `repeat`: repeat the last command

* <a id="third-button"></a>`third-button` **[ 1.9.10 ]**
  * type: string
  * default value: `popup`
  * values: `popup`, `mousepan`
  * Controls what the third mouse button does:
    * `popup`: display the popup menu
    * `mousepan`: mouse panning

* <a id="scroll-wheel"></a>`scroll-wheel` **[ 1.9.10 ]**
  * type: string
  * default value: `classic`
  * values: `classic`, `gtk`
  * Controls the binding of the mouse scroll wheel:
    * `classic`: zoom in/out,
     with `Ctrl` - horizontal scroll, with `Shift` - vertical scroll
    * `gtk`: vertical scroll,
     with `Shift` - horizontal scroll, with `Ctrl` - zoom in/out

* <a id="grid-mode"></a>`grid-mode` **[ 1.9.10 ]**
  * type: string
  * default value: `mesh`
  * values: `mesh`, `dots`, `none`
  * Sets the type of the grid.

* <a id="dots-grid-mode"></a>`dots-grid-mode` **[ 1.9.10 ]**
  * type: string
  * default value: `variable`
  * values: `variable`, `fixed`
  * Controls the mode of the dotted grid.
    In the `variable` mode, the grid spacing changes
    depending on the zoom factor. In the `fixed` mode, the grid always
    represents the same number of units as the snap-spacing. You can
    control the density of the grid using the `dots-grid-fixed-threshold` option.

* <a id="net-selection-mode"></a>`net-selection-mode` **[ 1.9.10 ]**
  * type: string
  * default value: `enabled_net`
  * values: `enabled_net`, `enabled_all`, `disabled`
  * Controls how many net segments are selected when you click at a net:
    * `enabled_all`:
      * first click selects the net itself
      * second click selects all nets directly connected to the selected one
      * third click in addition selects all nets with equal `netname` attributes
    * `enabled_net`:
      * first click selects the net itself
      * second click selects all nets directly connected to the selected one
    * `disabled`:
      * mouse clicks just selects the clicked net

* <a id="default-titleblock"></a>`default-titleblock` **[ 1.9.10 ]**
  * type: string
  * default value: `title-B.sym`
  * Symbol (usually, a title block) to be automatically added
    when a new page is created. If you do not want to use a
    title block, set this option to an empty string.

* <a id="use-toplevel-windows"></a>`use-toplevel-windows` **[ 1.9.11 ]**
  * type: boolean
  * default value: `false`
  * When docking windows GUI is off, allow the following widgets to act
    as top-level windows (do not stay on top of the main window):
    - Object properties
    - Text properties
    - Options
    - Log
    - Find text results
    - Page manager
    - Font selector
    - Color scheme editor

* <a id="small-placeholders"></a>`small-placeholders` **[ 1.9.11 ]**
  * type: boolean
  * default value: `true`
  * Draw either new (smaller) placeholders for missing schematic symbols
    (`true`), or classic ones (giant red triangles with an exclamation mark
    and two lines of text) if this option is set to `false`.


<a id="schematic.tabs"></a>`[schematic.tabs]` group:

* `show-close-button`
  * type: boolean
  * default value: `true`
  * Whether to show "close" button on each tab.

* `show-up-button`
  * type: boolean
  * default value: `true`
  * Whether to show "hierarchy up" button on each tab.

* `show-tooltips` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Whether to show tabs tooltips in tabbed GUI.


<a id="schematic.status-bar"></a>`[schematic.status-bar]` group:

* `show-mouse-buttons`
  * type: boolean
  * default value: `false`
  * Whether to show mouse buttons assignment indicators.

* `show-rubber-band`
  * type: boolean
  * default value: `true`
  * Whether to show net rubber band mode indicator.

* `show-magnetic-net`
  * type: boolean
  * default value: `true`
  * Whether to show magnetic net mode indicator.

* `status-bold-font`
  * type: boolean
  * default value: `false`
  * Whether to display the status line with bolder font weight.

* <a id="schematic.gui-status-active-color"></a>`status-active-color`
  * type: string
  * default value: `"green"`
  * Color to use for the status line text when some mode is activated.
    The string can be either one of a set of standard names
    (taken from the X11 `rgb.txt` file), or a hex value in the form `#rrggbb`.


<a id="schematic.undo"></a>`[schematic.undo]` group:

* `modify-viewport`
  * type: boolean
  * default value: `false`
  * Allow undo/redo operations to change pan and zoom.

* <a id="undo-control"></a>`undo-control` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the undo is enabled or not.

* <a id="undo-type"></a>`undo-type` **[ 1.9.10 ]**
  * type: string
  * default value: `disk`
  * values: `disk`, `memory`
  * Controls what kind of medium is used for storing undo data.
    The `disk` mechanism is nice because you get undo-level number of
    backups of the schematic written to disk as backups so you
    should never lose a schematic due to a crash.

* <a id="undo-levels"></a>`undo-levels` **[ 1.9.10 ]**
  * type: int
  * default value: 20
  * Determines the number of levels of undo.

* <a id="undo-panzoom"></a>`undo-panzoom` **[ 1.9.10 ]**
  * type: boolean
  * default value: `false`
  * Controls if pan or zoom commands are saved in the undo list.
    If this is enabled, then a pan or zoom will be considered
    a command and can be undone.


<a id="schematic.log-window"></a>`[schematic.log-window]` group:

* `font`
  * type: string
  * default value: `"Monospace 11"`
  * Custom font for the log window (e.g. `"Monospace 10"`).


<a id="schematic.macro-widget"></a>`[schematic.macro-widget]` group:

* `history-length`
  * type: integer
  * default value: 10
  * Maximum number of items to keep in the macro-widget command history.

* `font`
  * type: string
  * default value: `"Monospace 11"`
  * Font to be used to draw text in the macro-widget command entry.
    For example: `font=Monospace 12`


<a id="gschem"></a>`[gschem]` (`[schematic]` **[ 1.9.10 ]**) group:

* <a id="default-filename"></a>`default-filename`
  * type: string
  * default value: `"untitled"`
  * Default file name for any new schematic files.
    It is used to create filenames of the form `untitled_N.sch` where `N` is a number.


<a id="gschem.library"></a>`[gschem.library]` (`[schematic.library]` **[ 1.9.10 ]**) group:

* <a id="component-attributes"></a>`component-attributes`
  * type: string list
  * default value: `*`
  * List of attribute names (semicolon-separated) that are displayed in the component select dialog.
    An empty list will disable the attribute view.
    If the first list element is an asterisk `"*"`, all attributes will be displayed in the alphabetical order.

* <a id="sort"></a>`sort`
  * type: boolean
  * default value: `false`
  * If `true`, the component libraries are sorted alphabetically.
    Otherwise they are sorted in the order opposite to what they were added in.


<a id="gschem.printing"></a>`[gschem.printing]` (`[schematic.printing]` **[ 1.9.10 ]**) group:

* <a id="layout"></a>`layout`
  * type: string
  * default value: `auto`
  * values: `auto`, `portrait`, `landscape`
  * When using a paper size, set the orientation of the output.
    If `"auto"` layout is used, the orientation that best fits the drawing will be used.

* <a id="monochrome"></a>`monochrome`
  * type: boolean
  * default value: `false`
  * Toggle monochrome (`true`) or color (`false`) output.

* <a id="gschem.printing-paper"></a>`paper`
  * type: string
  * default value: `"iso_a4"`
  * Size the output for a particular paper size.
    The default value depends on the current locale.
    Described in the PWG 5101.1 standard (Printer Working
    Group ["Media Standardized Names"](http://www.pwg.org/standards.html#s5101)).
    Examples: `iso_a4`, `iso_a5`, `na_letter`.


<a id="schematic"></a>`[schematic]` group **[ 1.9.10 ]**:

* <a id="bus-ripper-size"></a>`bus-ripper-size` **[ 1.9.10 ]**
  * type: int
  * default value: 200
  * Sets the size of the auto bus rippers.

* <a id="bus-ripper-type"></a>`bus-ripper-type` **[ 1.9.10 ]**
  * type: string
  * default value: `component`
  * values: `component`, `net`
  * Sets the bus ripper type, either a symbol (`component`) or plain net.

* <a id="bus-ripper-symname"></a>`bus-ripper-symname` **[ 1.9.10 ]**
  * type: string
  * default value: `busripper-1.sym`
  * The default bus ripper symbol, used when the `schematic::bus-ripper-type`
    configuration key is set to "component". The symbol must exist in a
    component library.

* <a id="bus-ripper-rotation"></a>`bus-ripper-rotation` **[ 1.9.10 ]**
  * type: string
  * default value: `non-symmetric`
  * values: `non-symmetric`, `symmetric`
  * This deals with how the
    bus ripper symbol is rotated when it is auto added to a schematic.

* <a id="net-consolidate"></a>`net-consolidate` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Controls if the net consolidation code is used when schematics are read
    in, written to disk, and when nets are being drawn (does not consolidate
    when things are being copied or moved yet). Net consolidation is the
    connection of nets which can be combined into one.

* <a id="logging"></a>`logging` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Determines if the logging mechanism is enabled.

* <a id="log-window"></a>`log-window` **[ 1.9.10 ]**
  * type: string
  * default value: `later`
  * values: `later`, `startup`
  * Controls if the log window is shown when lepton-schematic is started up
    (`startup`), or not (`later`).

* <a id="auto-save-interval"></a>`auto-save-interval` **[ 1.9.10 ]**
  * type: int
  * default value: 120
  * Controls how often a backup copy is made, in seconds.
    The backup copy is made when you make some change to the schematic,
    and there were more than "interval" seconds from the last autosave.
    Autosaving will not be allowed if setting it to zero.


<a id="schematic.backup"></a>`[schematic.backup]` group **[ 1.9.10 ]**:

* <a id="create-files"></a>`create-files` **[ 1.9.10 ]**
  * type: boolean
  * default value: `true`
  * Enable the creation of backup files (`NAME.sch~`) when saving a schematic.


<a id="schematic.attrib"></a>`[schematic.attrib]` group **[ 1.9.10 ]**:

The first four parameters in this group replaces the deprecated options used
to be set in `gafrc` files.

* <a id="promote"></a>`promote` **[ 1.9.10 ]**
  * former `gafrc` option: `attribute-promotion`
  * type: boolean
  * default value: `true`
  * Set if attribute promotion occurs when you instantiate a component.
    Attribute promotion means that any floating (unattached) attribute
    which is inside a symbol gets attached to the newly inserted
    component when it is instantiated.

* <a id="always-promote"></a>`always-promote` **[ 1.9.10 ]**
  * former `gafrc` option: `always-promote-attributes`
  * type: string list
  * default value: `footprint;device;value;model-name`
  * The list of attributes that are always promoted
    regardless of their visibility.

* <a id="promote-invisible"></a>`promote-invisible` **[ 1.9.10 ]**
  * former `gafrc` option: `promote-invisible`
  * type: boolean
  * default value: `false`
  * Set if invisible floating attributes are promoted
    when a component is instantiated.

* <a id="keep-invisible"></a>`keep-invisible` **[ 1.9.10 ]**
  * former `gafrc` option: `keep-invisible`
  * type: boolean
  * default value: `true`
  * Do not change this option. Here's the original description from
    the `system-gafrc` file:
    *"If both `attribute-promotion` and `promote-invisible` are enabled,
    then this controls if invisible floating attributes are kept around
    in memory and NOT deleted. Having this enabled will keeps component
    slotting working. If `attribute-promotion` and `promote-invisible`
    are enabled and this keyword is disabled, then component slotting
    will NOT work (and maybe other functions which depend on hidden
    attributes, since those attributes are deleted from memory)."*

* <a id="symbol-attribs"></a>`symbol-attribs` **[ 1.9.12 ]**
  * type: string list
  * default value: `netname;footprint;value;refdes;source;model-name;
                    model;net;device;numslots;slot;slotdef;graphical;
                    description;documentation;symversion;comment;author;
                    dist-license;use-license;file`
  * The list specifies attributes presented in the `Add attribute` and
    `Edit attribute` dialogs for symbols and nets. The attribute names
    are case sensitive. The order of the names in the list determines
    the order they are displayed.
    <br />
    **Note:** The attribute names from parent configuration contexts are
    not inherited and will be overridden by the child context value.
    If the user will specify, e.g., `foo;bar` here, only these two names
    are displayed.
    <br />
    **Note:** For now the `symbol-attribs` and `pin-attribs` lists are
    displayed together, but this may change in future.

* <a id="pin-attribs"></a>`pin-attribs` **[ 1.9.12 ]**
  * type: string list
  * default value: `pinnumber;pinseq;pintype;pinlabel`
  * The list specifies attributes presented in the `Add attribute` and
    `Edit attribute` dialogs for pins. The attribute names
    are case sensitive. The order of the names in the list determines
    the order they are displayed.
    <br />
    **Note:** The attribute names from parent configuration contexts are
    not inherited and will be overridden by the child context value.
    If the user will specify, e.g., `foo;bar` here, only these two names
    are displayed.
    <br />
    **Note:** For now the `symbol-attribs` and `pin-attribs` lists are
    displayed together, but this may change in future.



### 2. lepton-netlist

<a id="gnetlist"></a>`[gnetlist]` (`[netlist]` **[ 1.9.10 ]**) group:

* <a id="default-net-name"></a>`default-net-name`
  * type: string
  * default value: `"unnamed_net"`
  * Default name used for nets for which the user has set
    no explicit name via the `netname=` or `net=` attributes.

* <a id="default-bus-name"></a>`default-bus-name`
  * type: string
  * default value: `"unnamed_bus"`
  * Default name used for buses for which the user has set
    no explicit name via the `netname=` or `net=` attributes.

* <a id="net-naming-priority"></a>`net-naming-priority`
  * type: string
  * default value: `net-attribute`
  * values: `net-attribute`, `netname-attribute`
  * Specify which attribute, `net` or `netname`,
    has priority if a net is found with two names. Any netname
    conflict will be resolved using the chosen attribute.


<a id="gnetlist.hierarchy"></a>`[gnetlist.hierarchy]` (`[netlist.hierarchy]` **[ 1.9.10 ]**) group:

* <a id="traverse-hierarchy"></a>`traverse-hierarchy`
  * type: boolean
  * default value: `true`
  * Turn on/off hierarchy processing.

* <a id="mangle-refdes-attribute"></a>`mangle-refdes-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `refdes` attributes.

* <a id="refdes-attribute-order"></a>`refdes-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `refdes` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* <a id="refdes-attribute-separator"></a>`refdes-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `refdes` attribute names.

* <a id="mangle-netname-attribute"></a>`mangle-netname-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `netname` attributes.

* <a id="netname-attribute-order"></a>`netname-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `netname` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* <a id="netname-attribute-separator"></a>`netname-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `netname` attribute names.

* <a id="mangle-net-attribute"></a>`mangle-net-attribute`
  * type: boolean
  * default value: `true`
  * Whether to mangle sub-schematic's `net` attributes.

* <a id="net-attribute-order"></a>`net-attribute-order`
  * type: boolean
  * default value: `false`
  * While mangling `net` attributes, whether to append (`false`)
    or prepend (`true`) sub-schematic's ones.

* <a id="net-attribute-separator"></a>`net-attribute-separator`
  * type: string
  * default value: `"/"`
  * Separator string used to form mangled `net` attribute names.



### 3. lepton-cli

The following settings controls the behaviour of `lepton-cli` utility
when it's invoked with the `export` command.

<a id="export"></a>`[export]` group:

* `align`
  * type: list of two doubles in the form `HALIGN;VALIGN` or string `"auto"`
  * default value: `"auto"`
  * Set how the drawing is aligned within the page. `HALIGN` controls the horizontal alignment, and `VALIGN` the vertical.
    Each alignment value should be in the range 0.0 to 1.0. The `"auto"` alignment is equivalent to a value of
    `0.5;0.5`, i.e. centered.

* `dpi`
  * type: integer
  * default value: `96`
  * Set the number of pixels per inch used when generating `PNG` output.

* <a id="export-font"></a>`font`
  * type: string
  * default value: `"Sans"`
  * Set the font to be used for drawing text.

* `layout`
  * type: string
  * default value: `auto`
  * values: `auto`, `portrait`, `landscape`
  * When using a paper size, set the orientation of the output. If `"auto"` layout is used,
    the orientation that best fits the drawing will be used.

* `margins`
  * type: list of four integers in the form `TOP;LEFT;BOTTOM;RIGHT`
  * default value: `18;18;18;18`
  * Set the widths of the margins to be used (the minimal distances from the sheet edges;
    actual margins may be larger if the sizes of the chosen paper do not meet the sizes of the printed schematic).

* `monochrome`
  * type: boolean
  * default value: `false`
  * Toggle monochrome (`true`) or color (`false`) output.

* <a id="export-paper"></a>`paper`
  * type: string
  * default value: `"iso_a4"`
  * Size the output for a particular paper size.
    The default value depends on the current locale.
    Described in the PWG 5101.1 standard (Printer Working
    Group ["Media Standardized Names"](http://www.pwg.org/standards.html#s5101)).
    Examples: `iso_a4`, `iso_a5`, `na_letter`.

* `size`
  * type: list of two doubles in the form `WIDTH;HEIGHT` or string `"auto"`
  * default value:
  * Size the output with specific dimensions. If the size is `"auto"`,
    select the size that best fits the drawing.
    This overrides the `paper` key (see the previous entry).

