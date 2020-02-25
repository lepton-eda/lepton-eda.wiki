# Deprecated settings

When running tools from the Lepton EDA suite, you sometimes may see
a warning like this:

```
WARNING: The RC file function 'hierarchy-uref-separator' is deprecated.
RC configuration functions will be removed in an upcoming Lepton EDA
release. Please use .conf configuration files instead:
https://github.com/lepton-eda/lepton-eda/wiki/Configuration-Settings

Put the following lines into the geda.conf file (in current directory)
or geda-user.conf (in user's configuration directory, typically
$HOME/.config/lepton-eda/), replacing MYVALUE with the desired
option's value:

[gnetlist.hierarchy]
refdes-attribute-separator=MYVALUE
```

It means that the option you are trying to set in the *old-style*
configuration file (e.g. in `gnetlistrc`, `gschemrc`) has been replaced
by the new one, and it should be defined in one of the `*.conf`
configuration files, as described in the
[Overview](Configuration-Settings#user-content-overview) section.
Old settings are still valid, but they will be removed in future
releases, hence the warning.

**Note:** if some option is present in both (new and old) configuration files,
then the value from the old configuration file will take precedence.

Deprecated settings are listed in the tables below (the new settings in the right
column are shown in the form `[group_name]::key_name`).
Also, they can be found in the [geda-deprecated-config.scm](https://github.com/lepton-eda/lepton-eda/blob/master/liblepton/scheme/geda-deprecated-config.scm)
file (look for `define-rc-deprecated-config` entries there).

<a id="deprecated-gafrc"></a>

\# | Old *gafrc* file options  | New options
---|---------------------------|--------------------------------------
1  | attribute-promotion       | [schematic.attrib]::[promote](Configuration-Settings#user-content-promote)
2  | always-promote-attributes | [schematic.attrib]::[always-promote](Configuration-Settings#user-content-always-promote)
3  | promote-invisible         | [schematic.attrib]::[promote-invisible](Configuration-Settings#user-content-promote-invisible)
4  | keep-invisible            | [schematic.attrib]::[keep-invisible](Configuration-Settings#user-content-keep-invisible)
5  | bus-ripper-symname        | [schematic]::[bus-ripper-symname](Configuration-Settings#user-content-bus-ripper-symname)
6  | make-backup-files         | [schematic.backup]::[create-files](Configuration-Settings#user-content-create-files)

<a id="deprecated-gnetlistrc"></a>

\# | Old *gnetlistrc* file options | New options
---|-------------------------------|----------------------------------------------------------------------------------
1  | hierarchy-netattrib-mangle    | [gnetlist.hierarchy]::[mangle-net-attribute](Configuration-Settings#user-content-mangle-net-attribute)
2  | hierarchy-netattrib-order     | [gnetlist.hierarchy]::[net-attribute-order](Configuration-Settings#user-content-net-attribute-order)
3  | hierarchy-netattrib-separator | [gnetlist.hierarchy]::[net-attribute-separator](Configuration-Settings#user-content-net-attribute-separator)
4  | hierarchy-netname-mangle      | [gnetlist.hierarchy]::[mangle-netname-attribute](Configuration-Settings#user-content-mangle-netname-attribute)
5  | hierarchy-netname-order       | [gnetlist.hierarchy]::[netname-attribute-order](Configuration-Settings#user-content-netname-attribute-order)
6  | hierarchy-netname-separator   | [gnetlist.hierarchy]::[netname-attribute-separator](Configuration-Settings#user-content-netname-attribute-separator)
7  | hierarchy-traversal           | [gnetlist.hierarchy]::[traverse-hierarchy](Configuration-Settings#user-content-traverse-hierarchy)
8  | hierarchy-uref-mangle         | [gnetlist.hierarchy]::[mangle-refdes-attribute](Configuration-Settings#user-content-mangle-refdes-attribute)
9  | hierarchy-uref-order          | [gnetlist.hierarchy]::[refdes-attribute-order](Configuration-Settings#user-content-refdes-attribute-order)
10 | hierarchy-uref-separator      | [gnetlist.hierarchy]::[refdes-attribute-separator](Configuration-Settings#user-content-refdes-attribute-separator)
11 | net-naming-priority           | [gnetlist]::[net-naming-priority](Configuration-Settings#user-content-net-naming-priority)
12 | unnamed-busname               | [gnetlist]::[default-bus-name](Configuration-Settings#user-content-default-bus-name)
13 | unnamed-netname               | [gnetlist]::[default-net-name](Configuration-Settings#user-content-default-net-name)



<a id="deprecated-gschemrc"></a>

\# |  Old *gschemrc* file options | New options
---|------------------------------|----------------------------------------------------------------
1  | untitled-name                | [gschem]::[default-filename](Configuration-Settings#user-content-default-filename)
2  | sort-component-library       | [gschem.library]::[sort](Configuration-Settings#user-content-sort)
3  | component-dialog-attributes  | [gschem.library]::[component-attributes](Configuration-Settings#user-content-component-attributes)
4  | print-orientation            | [gschem.printing]::[layout](Configuration-Settings#user-content-layout)
5  | print-color                  | [gschem.printing]::[monochrome](Configuration-Settings#user-content-monochrome)
6  | print-paper                  | [gschem.printing]::[paper](Configuration-Settings#user-content-gschem.printing-paper)
