**Note: This wiki page will be moved to the [main gEDA wiki](http://geda.seul.org/wiki) when I get back editing privileges there.**

This page describes the "libgedacairo" development branch and its current status.  See also [the Launchpad blueprint](https://blueprints.launchpad.net/geda/+spec/libgedacairo).

## Overview

Currently, schematic and symbol rendering in [gEDA](http://www.gpleda.org/) is carried out in two places:

* `libgeda` provides an engine for generating PostScript for printing.
* `gschem` uses Cairo to render to the screen and to images.

This is problematic, because the two rendering systems work in totally different ways and often get different results.  A good example of this is the font rendering -- despite quite a lot of effort, we've never managed to get printed output looking exactly the same as the on-screen rendering.

There two several main objectives for the `libgedacairo` rendering library:

1. Factor out the Cairo rendering code from `gschem` so that it can be re-used in other applications, providing an easy-to-use and well-documented interface.

2. Replace the two existing rendering systems with just one that is suitable for both printing and raster rendering, in order to increase maintainability.

## Current status

The code is available in Peter Brett's [libgedacairo branch](https://github.com/peter-b/geda-gaf/tree/libgedacairo).  This branch is regularly rebased; it's unwise to use it as the base of any significant development.

### libgedacairo itself

At the moment, all of the core functionality for the library is implemented.  The library is based on the [GObject](http://developer.gnome.org/gobject/stable/) type system, and provides one main `EdaRenderer` class. This class is a high-level interface to the drawing system, and has three rendering methods:

* `eda_renderer_draw()` for drawing objects themselves;
* `eda_renderer_draw_grips()` for drawing handles for modifying objects;
* `eda_renderer_draw_cues()` for drawing overlaid cues (such as net junction dots and unconnected net endpoint markers).

The `EdaRenderer` drawing methods are based on lower-level primitive drawing functions, which manage coordinate transformations and hinting.  These are also accessible to library users, and are useful e.g. for drawing rubber band or other overlay/hint graphics.

**Still to do:** Add `libgedacairo.pc` to help 3rd party applications; API documentation; arc and picture drawing under transformation.

### Integration into gschem

Good progress has been made on integrating `libgedacairo` into `gschem`.  All of the normal rendering operations now take place via an `EdaRenderer`.  The current problems are with "rubber" rendering.  At the moment, objects being created or modified are rendered directly from parameters stored in `GSCHEM_TOPLEVEL`.  Ideally, `gschem` should create a temporary `OBJECT`, and render it the normal way.

There are also some rudimentary, initial patch for printing using `libgedacairo` via native print dialogs.