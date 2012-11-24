## Overview

**This page describes the ["config-sys-transition" blueprint](https://blueprints.launchpad.net/geda/+spec/config-sys-transition) on Launchpad.**

gEDA has a fairly serious security vulnerability in the fact that it executes rc files from project directories. A better solution would be not to execute configuration files at all. The next step is to get all tools to load the new configuration files, and for existing configuration variables to be redefined to be based on the new configuration system, all while maintaining backward compatibility.

## Current status

This blueprint is still in the progress of being defined.

## Tasks

1. Get applications to load the new configuration files.  This can be carried out initially by hooking into the libgeda `g_rc_parse` functions in `libgeda/src/g_rc.c`.

2. Ensure that the appropriate configuration context can be accessed while loading an RC file, probably by using a Guile fluid and a new `g_rc_get_config()` function.

3. Start porting less frequently-accessed / widely-used configuration variables over to the new config system, in a backwards-compatible way.  For example, add `(gschem deprecated-config)` Scheme module, containing definitions of Scheme functions that replace legacy RC functions with calls to the new config system.  Make sure they also print a "deprecated" warning message.

4. Remaining configuration variable will need handling more carefully.  Particular difficulties will be presented by items that have very complex interactions (e.g. component library) or that are likely to be accessed very frequently and that may have performance implications (e.g. anything affecting rendering or netlisting).

Configuration UI and writeback of changed configuration variables is _not_ within the scope of this blueprint.