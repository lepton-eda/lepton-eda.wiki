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

This project has been completed, and will be released in [gEDA/gaf 1.9.0](https://launchpad.net/geda/+milestone/1.9.0).