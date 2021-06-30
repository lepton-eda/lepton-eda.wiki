The classic screenshot: <a href='https://github.com/lepton-eda/lepton-eda/tree/master/examples/lightning_detector'>lightning detector</a> example schematic, dark color scheme:
<br />
<br />
![lepton_lightning_classic](screenshots/lepton_lightning_classic.png)
<br />
<br />

lepton-schematic 1.9.8 under [CYGWIN](https://cygwin.com/) on Windows 7:
<br />
<br />
![Screenshot by dmn](screenshots/lepton_cygwin_sep2019.png)
<br />
<br />

<u>Add Component Dialog</u>
<br />
Working with symbol libraries: searchable tree of available symbols,
preview, a list of current component's attributes
(configurable: <a href='https://github.com/lepton-eda/lepton-eda/wiki/Configuration-Settings#user-content-gschem.library'>schematic.library::component-attributes</a>).
The "In Use" tab lists symbols already added to the schematic.
<br />
<br />
![lepton_add_component](screenshots/lepton_add_component.png)
<br />
<br />

<u>Attributes Editor</u>
<br />
Examine, modify, add/remove attributes of the selected component.
Change visibility: show name, value or both; hide them.
Inherited attributes (grayed out) are those available inside
a symbol file. You can <kbd>right click-&gt;Promote</kbd> them,
i.e. add to the schematic.
<br />
<br />
![lepton_attributes_editor](screenshots/lepton_attributes_editor.png)
<br />
<br />

Adding a new attribute.
<br />
Click on the expander to show/hide the "Add Attribute" section:
<br />
<br />
![lepton_add_attribute](screenshots/lepton_add_attribute.png)
<br />
<br />

<u>Page Manager</u>
<br />
Show opened schematic files. Examine parent/child relationship
of hierarchical schematics, as well as schematics and symbols.
Open and close pages, switch between them.
<br />
<br />
![lepton_page_manager](screenshots/lepton_page_manager.png)
<br />
<br />

<u>Color Scheme Editor</u>
<br />
Design your own color scheme (<kbd>View-&gt;Color Scheme Editor...</kbd>).
<br />
Choose the color you want to edit from the drop-down box,
e.g. background, graphics or text.
Whenever controls in the editor are adjusted, it is
immediately reflected in the schematic.
Save the color scheme and load it on startup from the
<a href='https://graahnul-grom.github.io/ref-manual/lepton/gschemrc.html#gschemrc'>gschemrc</a>
configuration file.
<br />
See also the <a href='https://graahnul-grom.github.io/cs/index.html'>Color Schemes</a>
page at graahnul-grom.github.io.
<br />
<br />
![lepton_color_scheme_editor](screenshots/lepton_color_scheme_editor.png)
<br />
<br />

Let us slightly adjust the colors. I think it's much better now:
<br />
<br />
![lepton_color_scheme_editor_2](screenshots/lepton_color_scheme_editor_2.png)
<br />
<br />

<u>Font Selector</u>
<br />
Use <kbd>Options-&gt;Font..</kbd> to select a schematic font:
click <kbd>Apply</kbd> to see the changes,
permanently save them with <kbd>Save...</kbd>
<br />
Please note that a font size shown in the font
selection dialog only affects the preview there.
To set the font size adjust the <a href='https://github.com/lepton-eda/lepton-eda/wiki/Configuration-Settings#user-content-text-size'>
schematic.gui::text-size</a> configuration parameter (10 by default).
<br />
<br />
![lepton_select_font](screenshots/lepton_select_font.png)
<br />
<br />

Use lepton-schematic as a general-purpose drawing tool:
<br />
<br />
![rocket_science](screenshots/rocket_science.png)
<br />
<br />

<u>Macro widget</u>
<br />
Press <kbd>:</kbd> to open the prompt: execute Guile code directly in lepton-schematic.
<br />
It supports command history:
<br />
<br />
![lepton_macro_history](screenshots/lepton_macro_history.png)
<br />
<br />
and commands autocompletion:
<br />
<br />
![lepton_macro_autocomplete](screenshots/lepton_macro_autocomplete.png)
<br />
<br />
