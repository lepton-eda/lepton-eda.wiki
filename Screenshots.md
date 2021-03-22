The classic screenshot: <a href='https://github.com/lepton-eda/lepton-eda/tree/master/examples/lightning_detector'>lightning detector</a> example schematic, dark color scheme:
<br />
![lepton_lightning_classic](screenshots/lepton_lightning_classic.png)
<br />

lepton-schematic 1.9.8 under [CYGWIN](https://cygwin.com/) on Windows 7:
<br />
![Screenshot by dmn](screenshots/lepton_cygwin_sep2019.png)
<br />

Add component dialog:
<br />
Working with symbol libraries: searchable tree of available symbols,
preview, a list of current component's attributes
(configurable: <a href='https://github.com/lepton-eda/lepton-eda/wiki/Configuration-Settings#user-content-gschem.library'>schematic.library::component-attributes</a>).
The "In Use" tab lists symbols already added to the schematic.
<br />
![lepton_add_component](screenshots/lepton_add_component.png)
<br />

Attributes editor:
<br />
Examine, modify, add/remove attributes of the selected component.
Change visibility: show name, value or both; hide them.
Inherited attributes (grayed out) are those available inside
a symbol file. You can <kbd>right click-&gt;Promote</kbd> them,
i.e. add to the schematic.
<br />
![lepton_add_component](screenshots/lepton_attributes_editor.png)
<br />
<br />

Page manager:
<br />
Show opened schematic files. Examine parent/child relationship
of hierarchical schematics, as well as schematics and symbols.
Open and close pages, switch between them.
<br />
![lepton_page_manager](screenshots/lepton_page_manager.png)
<br />

Color scheme editor:
<br />
Design your own color scheme.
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

Let us slightly adjust the colors. I think it's much better now:
<br />
![lepton_color_scheme_editor_2](screenshots/lepton_color_scheme_editor_2.png)
<br />

Font selector:
<br />
Use <kbd>Options-&gt;Font..</kbd> to select a schematic font:
click <kbd>Apply</kbd> to see the changes,
permanently save them with <kbd>Save...</kbd>
<br />
Please note that a font size shown in the font
selection dialog only affects the preview there.
To set the font size adjust the <a href='https://github.com/lepton-eda/lepton-eda/wiki/Configuration-Settings#user-content-text-size'>
schematic.gui::text-size</a> configuration parameter.
<br />
<br />
![lepton_select_font](screenshots/lepton_select_font.png)
<br />
![lepton_select_font_2](screenshots/lepton_select_font_2.png)
<br />
![lepton_select_font_save_cfg](screenshots/lepton_select_font_save_cfg.png)
<br />

