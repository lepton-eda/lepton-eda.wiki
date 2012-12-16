## Overview

**This page describes the ["config-sys-transition" blueprint](https://blueprints.launchpad.net/geda/+spec/config-sys-transition) on Launchpad.**

gEDA has a fairly serious security vulnerability in the fact that it executes rc files from project directories. A better solution would be not to execute configuration files at all. The next step is to get all tools to load the new configuration files, and for existing configuration variables to be redefined to be based on the new configuration system, all while maintaining backward compatibility.

## Current status

Simpler configuration variables are in the process of being ported.

This blueprint depends on the ["per-project-libraries" blueprint](https://blueprints.launchpad.net/geda/+spec/per-project-libraries).

## Tasks

1. Get applications to load the new configuration files.  This can be carried out initially by hooking into the libgeda `g_rc_parse` functions in `libgeda/src/g_rc.c`.  **DONE**; see [commit 603f0c3c](https://github.com/peter-b/geda-gaf/commit/603f0c3cb51c87ef5d15f8593a8b04005ecb3369).

2. Ensure that the appropriate configuration context can be accessed while loading an RC file, by using a Guile fluid and a new `g_rc_rc_config()` function.  **DONE**; see [commit 603f0c3c](https://github.com/peter-b/geda-gaf/commit/603f0c3cb51c87ef5d15f8593a8b04005ecb3369).

3. Start porting less frequently-accessed / widely-used configuration variables over to the new config system, in a backwards-compatible way.  Add `geda-deprecated-config` Scheme file containing definitions of Scheme functions that replace legacy RC functions with calls to the new config system.  Make sure they also print a "deprecated" warning message.  **IN PROGRESS**; see [commit 5fbfd797](https://github.com/peter-b/geda-gaf/commit/5fbfd797aba9b6c14677c270e9edd0e8d0a14da7) and list of config variables below.

4. Get gschem to save its dialog geometry to the user config file. **DONE**; see [commit 671a2e37](https://github.com/peter-b/geda-gaf/commit/671a2e37743f0c02400d2a1bacb18e1a9e17fdb8).

5. Remaining configuration variable will need handling more carefully.  Particular difficulties will be presented by items that have very complex interactions (e.g. component library) or that are likely to be accessed very frequently and that may have performance implications (e.g. anything affecting rendering or netlisting).

Configuration UI and writeback of changed configuration variables is _not_ within the scope of this blueprint.

## List of RC configuration functions

This section lists known functions used in RC files for configuration purposes, and any notes on how to transition them.

### libgeda

* `untitled-name`: **gschem→default-filename** = _[string]_ Default filename base for newly-created schematic files.

Not ported yet:

* `component-library`
* `component-library-command`
* `component-library-funcs`
* `reset-component-library`
* `source-library`
* `source-library-search`
* `reset-source-library`
* `world-size`
* `scheme-directory`
* `bitmap-directory`
* `bus-ripper-symname`
* `attribute-promotion`
* `promote-invisible`
* `keep-invisible`
* `always-promote-attributes`
* `make-backup-files`
* `print-color-map`

### gschem

Ported:

* `print-paper`: **gschem.printing→paper** = _[string]_ PWG 5101.1-2002 paper name.
* `print-orientation`: **gschem.printing→layout** = _[string]_ `landscape` or `portrait` or `auto` (choose best fit for drawing).
* `print-color`: **gschem.printing→monochrome** = _[boolean]_ if true, use monochrome color map.
* `sort-component-library`: **gschem.library→sort** = _[boolean]_ if true, sort libraries by name in the component library window.
* `component-dialog-attributes`: **gschem.library→component-attributes** = _[string]_ `*` to display all attributes, or empty to display none; or _[string list]_ list of attributes to show.
* `net-style`: Remove.
* `bus-style`: Remove.
* `pin-style`: Remove.
* `line-style`: Remove.
* `net-endpoint-mode`: Remove.
* `net-midpoint-mode`: Remove.
* `object-clipping`: Remove.
* `text-origin-marker`: Remove.
* `text-display-zoomfactor`: Remove.
* `text-feedback`: Remove.
* `scrollbar-update`: Remove.

Not ported yet:

* `net-direction-mode`
* `net-selection-mode`
* `zoom-with-pan`
* `action-feedback-mode`
* `scrollbars`
* `embed-components`
* `logging`
* `text-size`
* `snap-size`
* `text-caps-style`
* `logging-destination`
* `attribute-name`
* `image-color`
* `image-size`
* `log-window`
* `log-window-type`
* `third-button`
* `middle-button`
* `scroll-wheel`
* `net-consolidate`
* `file-preview`
* `enforce-hierarchy`
* `fast-mousepan`
* `raise-dialog-boxes-on-expose`
* `continue-component-place`
* `undo-levels`
* `undo-control`
* `undo-type`
* `undo-panzoom`
* `draw-grips`
* `netconn-rubberband`
* `magnetic-net-mode`
* `add-menu`
* `window-size`
* `warp-cursor`
* `toolbars`
* `handleboxes`
* `bus-ripper-size`
* `bus-ripper-type`
* `bus-ripper-rotation`
* `force-boundingbox`
* `dots-grid-dot-size`
* `dots-grid-mode`
* `dots-grid-fixed-threshold`
* `mesh-grid-display-threshold`
* `add-attribute-offset`
* `mousepan-gain`
* `keyboardpan-gain`
* `select-slack-pixels`
* `zoom-gain`
* `scrollpan-steps`
* `auto-save-interval`

### gnetlist

* `unnamed-netname`: **gnetlist→default-net-name** = _[string]_ Default base name for otherwise-unnamed nets.
* `unnamed-busname`: **gnetlist→default-bus-name** = _[string]_ Default base name for otherwise-unnamed buses.
* `hierarchy-traversal`: **gnetlist→traverse-hierarchy** = _[boolean]_ if true, carry out hierarchical schematic processing.
* `net-naming-priority`: **gnetlist→net-naming-priority** = _[string]_ `net-attribute` to prioritise net names found from `net=` attributes attached to components, or `netname-attribute` to prioritise names from `netname=` attributes attached to net segments.

Not ported yet:

* `hierarchy-uref-mangle`
* `hierarchy-netname-mangle`
* `hierarchy-netattrib-mangle`
* `hierarchy-uref-separator`
* `hierarchy-netname-separator`
* `hierarchy-netattrib-separator`
* `hierarchy-netattrib-order`
* `hierarchy-netname-order`
* `hierarchy-uref-order`