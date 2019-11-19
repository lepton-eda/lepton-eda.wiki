## Introduction

This document describes the `Lepton EDA` suite configuration system.
<br />
The information on this page is relevant to the latest version released ([1.9.9](https://github.com/lepton-eda/lepton-eda/releases/tag/1.9.9-20191003)).
<br />
<br />
Currently, there are two types of configuration files.
  1. Traditionally, gEDA and Lepton EDA settings were stored as Scheme source code
files, and some of them are still in use: `gafrc` and `gschemrc`.
The work is underway to convert these to the new configuration system.
  2. New settings are stored in `*.conf` ini-like text files and can be accessed
using the `lepton-cli config` command.



## Table of contents
* [Resources](#user-content-resources)
* [Overview](#user-content-overview)
* [Configuration settings for tools in the Lepton EDA suite](#user-content-configuration-settings-for-tools-in-the-lepton-eda-suite)
  * [lepton-schematic](#user-content-1-lepton-schematic-former-gschem)
  * [lepton-netlist](#user-content-2-lepton-netlist-former-gnetlist)
  * [lepton-cli](#user-content-3-lepton-cli-former-gaf)
* [Deprecated settings](#user-content-deprecated-settings)
* [Obsolete settings](#user-content-obsolete-settings)



## Resources

#### Documentation
* lepton-cli [man page](https://graahnul-grom.github.io/ref-man/lepton-cli.html)
* gschemrc [options](https://graahnul-grom.github.io/lepton-schematic-and-system-gschemrc.html) for lepton-schematic (defined in the [conf/schematic/options.scm](https://github.com/lepton-eda/lepton-eda/blob/master/schematic/scheme/conf/schematic/options.scm) file)
* Configuration system [specification](https://github.com/lepton-eda/lepton-eda/blob/master/docs/specifications/config-api.txt)
* Lepton EDA Scheme [reference manual](https://graahnul-grom.github.io/ref-scheme-api/index.html) - chapter 2.5: [configuration functions](https://graahnul-grom.github.io/ref-scheme-api/Configuration-functions.html)

#### Web pages
* Lepton EDA [home page](https://github.com/lepton-eda/lepton-eda)
* gitter.im [chat room](https://gitter.im/Lepton-EDA/Lobby): get in touch with Lepton EDA users and developers
* gEDA [mailing lists](http://wiki.geda-project.org/geda:mailinglists)
* [dmn](https://github.com/graahnul-grom)'s lepton [page](https://graahnul-grom.github.io/)

#### Utilities
* GUI configuration utility: [lepton-conf](https://github.com/graahnul-grom/lepton-conf) ([screenshots](https://graahnul-grom.github.io/lepton-conf))

#### Other resources (outdated, but may be useful)
* gaf (lepton-cli's old name) [wiki page](http://wiki.geda-project.org/geda:gaf_utility)
* gschem [user guide](http://wiki.geda-project.org/geda:gschem_ug) - [configuring gschem](http://wiki.geda-project.org/geda:gschem_ug:config)



## Overview

Below is a simplified description of how to work with new configuration system.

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
  * configuration file: [`geda-system.conf`](https://github.com/lepton-eda/lepton-eda/blob/1.9.9-20191003/liblepton/lib/geda-system.conf)
  * configuration file location: `$PREFIX/share/lepton-eda/`
    (`$PREFIX` is the installation prefix, e.g. `/usr` or `/usr/local`)
  * parent context: `DEFAULT`
  * `lepton-cli config` option to access this context: `--system`

* `USER`
  * contains per-user settings
  * configuration file: `geda-user.conf`
  * configuration file location: `$XDG_CONFIG_HOME/lepton-eda/`
    (`$XDG_CONFIG_HOME` usually expands to `$HOME/.config`)
  * parent context: `SYSTEM`
  * `lepton-cli config` option to access this context: `--user`

* `PATH`
  * contains settings for a directory
  * configuration file: `geda.conf`
  * configuration file location: current directory (or directory specified by `PATH`)
  * parent context: `USER`
  * `lepton-cli config` option to access this context: `--project[=PATH]`

* `CACHE`
  * contains program-specific settings (dialog geometry, command history, etc.;
    normally, you do not use it directly)
  * configuration file: `gui.conf`
  * configuration file location: `$XDG_CACHE_HOME/lepton-eda/`
    (`$XDG_CACHE_HOME` usually expands to `$HOME/.cache`)
  * parent context: none
  * `lepton-cli config` option to access this context: `--cache`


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

`OPTION` can be `--system`, `--user`, `--project[=PATH]` or `--cache` to
access the `SYSTEM`, `USER`, `PATH` or `CACHE` context, respectively.

For example, to get value of the `use-docks` key from the `schematic.gui`
group in the `USER` configuration context, issue the following command:

```sh
$ lepton-cli config --user "schematic.gui" "use-docks"
false
```

To set that value to `true` for configuration in the current directory, type:

```sh
$ lepton-cli config --project "schematic.gui" "use-docks" "true"
```



## Configuration settings for tools in the Lepton EDA suite

### 1. lepton-schematic

`[schematic.gui]` group:

* `use-docks`
  * type: boolean
  * default value: `false`
  * How to display widgets: as dialogs (`false`) or inside the dock widgets (`true`).

* `use-tabs`
  * type: boolean
  * default value: `true`
  * Whether to use tabbed GUI: display each schematic in its own tab
    within GtkNotebook widget.

* `font`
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


`[schematic.tabs]` group:

* `show-close-button`
  * type: boolean
  * default value: `true`
  * Whether to show "close" button on each tab.

* `show-up-button`
  * type: boolean
  * default value: `true`
  * Whether to show "hierarchy up" button on each tab.


`[schematic.status-bar]` group:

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

* `status-active-color`
  * type: string
  * default value: `"green"`
  * Color to use for the status line text when some mode is activated.
    The string can be either one of a set of standard names
    (taken from the X11 `rgb.txt` file), or a hex value in the form `#rrggbb`.


`[schematic.undo]` group:

* `modify-viewport`
  * type: boolean
  * default value: `false`
  * Allow undo/redo operations to change pan and zoom.


`[schematic.log-window]` group:

* `font`
  * type: string
  * default value: `"Monospace 11"`
  * Custom font for the log window (e.g. `"Monospace 10"`).


`[schematic.macro-widget]` group:

* `history-length`
  * type: integer
  * default value: 10
  * Maximum number of items to keep in the macro-widget command history.

* `font`
  * type: string
  * default value: `"Monospace 11"`
  * Font to be used to draw text in the macro-widget command entry.
    For example: `font=Monospace 12`


`[gschem]` group:

* <a id="default-filename"></a>`default-filename`
  * type: string
  * default value: `"untitled"`
  * Default file name for any new schematic files.
    It is used to create filenames of the form `untitled_N.sch` where `N` is a number.


`[gschem.library]` group:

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


`[gschem.printing]` group:

* <a id="layout"></a>`layout`
  * type: string
  * default value: `"auto"`
  * When using a paper size, set the orientation of the output.
    If `"auto"` layout is used, the orientation that best fits the drawing will be used.
    Possible values: `"portrait"`, `"landscape"`, or `"auto"`.

* <a id="monochrome"></a>`monochrome`
  * type: boolean
  * default value: `false`
  * Toggle monochrome (`true`) or color (`false`) output.

* <a id="paper"></a>`paper`
  * type: string
  * default value: `"iso_a4"`
  * Size the output for a particular paper size.
    The default value depends on the current locale.
    Described in the PWG 5101.1 standard (Printer Working
    Group ["Media Standardized Names"](http://www.pwg.org/standards.html#s5101)).
    Examples: `iso_a4`, `iso_a5`, `na_letter`.

`[*.dialog-geometry.*]` groups:

These contains size/position information for various `lepton-schematic` dialogs and widgets.
The settings are saved and restored automatically, so you
do not need to work with them. `lepton-conf` utility, for example,
does not display them at all.
As of [566ad78](https://github.com/lepton-eda/lepton-eda/commit/566ad78c4585b418f50ed594c5bc5c74cf342d62) these settings are stored separately
within new `CACHE` configuration context and do not clutter the user configuration file.


### 2. lepton-netlist

`[gnetlist]` group:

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
  * default value: `"net-attribute"`
  * Specify which attribute, `net` (`"net-attribute"`) or `netname` (`"netname-attribute"`),
    has priority if a net is found with two names. Any netname
    conflict will be resolved using the chosen attribute.


`[gnetlist.hierarchy]` group:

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
when it's invoked with `export` command.

`[export]` group:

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

* `font`
  * type: string
  * default value: `"Sans"`
  * Set the font to be used for drawing text.

* `layout`
  * type: predefined string: `"portrait"`, `"landscape"`, or `"auto"`
  * default value: `"auto"`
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

* `paper`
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
    This overrides the `paper` key (see previous entry).



## Deprecated settings

When running tools from Lepton EDA (or geda-gaf) you sometimes see a warnings
like this:
```
WARNING: The RC file function 'hierarchy-uref-separator' is deprecated.
RC configuration functions will be removed in an upcoming gEDA
release.  Please use configuration files instead.
```

It means that you are trying to use *old-style* configuration settings
(set via `guile` source code files, e.g. `gnetlistrc`)
for which *new-style* counterpart (stored in `geda.conf` file, set by `lepton-cli config`)
is implemented. Old settings are still valid, but they will be
removed in future releases, hence the warning.

Deprecated settings (for which warnings are generated) can be found in
[geda-deprecated-config.scm](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/scheme/geda-deprecated-config.scm)
file. Now (14 April 2018) this file has the same contents for both Lepton EDA and geda-gaf,
so this documentation section is relevant to both distributions.

As can be seen on *geda-user* mailing list, the most confusing stuff is configuration
for `gnetlist` (`lepton-netlist`). So here we list old and new netlister settings
side-by-side to assist users with migration.
*Old-style* settings are read from `gnetlistrc` file, *new-style* - from `geda.conf` file.

**Note:** if some keys are present in both config files, those from `gnetlistrc` will be used.

In the table below new settings are listed in the form `[group]::key`.
All settings are described above ([Configuration settings for tools in the Lepton EDA suite](#s3) section).
Information on how to read and write them can be found in [Overview](#s2).

`gnetlistrc`                   | `geda.conf`
-------------------------------|---------------------------------------------------
unnamed-netname                | [gnetlist]::[default-net-name](#default-net-name)
unnamed-busname                | [gnetlist]::[default-bus-name](#default-bus-name)
net-naming-priority            | [gnetlist]::[net-naming-priority](#net-naming-priority)
hierarchy-traversal            | [gnetlist.hierarchy]::[traverse-hierarchy](#traverse-hierarchy)
hierarchy-uref-mangle          | [gnetlist.hierarchy]::[mangle-refdes-attribute](#mangle-refdes-attribute)
hierarchy-uref-order           | [gnetlist.hierarchy]::[refdes-attribute-order](#refdes-attribute-order)
hierarchy-uref-separator       | [gnetlist.hierarchy]::[refdes-attribute-separator](#refdes-attribute-separator)
hierarchy-netname-mangle       | [gnetlist.hierarchy]::[mangle-netname-attribute](#mangle-netname-attribute)
hierarchy-netname-order        | [gnetlist.hierarchy]::[netname-attribute-order](#netname-attribute-order)
hierarchy-netname-separator    | [gnetlist.hierarchy]::[netname-attribute-separator](#netname-attribute-separator)
hierarchy-netattrib-mangle     | [gnetlist.hierarchy]::[mangle-net-attribute](#mangle-net-attribute)
hierarchy-netattrib-order      | [gnetlist.hierarchy]::[net-attribute-order](#net-attribute-order)
hierarchy-netattrib-separator  | [gnetlist.hierarchy]::[net-attribute-separator](#net-attribute-separator)


Other deprecated configuration settings:

`gschemrc`                     | `geda.conf`
-------------------------------|---------------------------------------------------
untitled-name                  | [gschem]::[default-filename](#default-filename)
sort-component-library         | [gschem.library]::[sort](#sort)
component-dialog-attributes    | [gschem.library]::[component-attributes](#component-attributes)
print-orientation              | [gschem.printing]::[layout](#layout)
print-color                    | [gschem.printing]::[monochrome](#monochrome)
print-paper                    | [gschem.printing]::[paper](#paper)



## Obsolete settings

The following *old-style* configuration settings are no longer used.
An attempt to use them will produce a warning like this:
```
WARNING: The RC file function 'postscript-prolog' is deprecated and does nothing.
```

* `libgeda` (`liblepton`):
  * postscript-prolog
  * world-size

* `gnetlist` (`lepton-netlist`):
  * gnetlist-version

* `gschem` (`lepton-schematic`):
  * output-capstyle
  * output-color
  * output-orientation
  * output-type
  * paper-size
  * paper-sizes
  * print-command
  * setpagedevice-orientation
  * setpagedevice-pagesize
  * net-style
  * bus-style
  * pin-style
  * line-style
  * net-endpoint-mode
  * net-midpoint-mode
  * object-clipping
  * text-origin-marker
  * text-display-zoomfactor
  * text-feedback
  * scrollbar-update
  * add-attribute-offset
  * logging-destination
  * log-window-type
  * raise-dialog-boxes-on-expose
  * image-size
  * image-color
  * window-size

