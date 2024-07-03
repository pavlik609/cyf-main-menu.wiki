# Welcome to the FakeUI <sup><sup>(Speeds version)</sup></sup> wiki!
## Syntax
 - ${{\textsf{\color{red} < DEV >\}}}\$ - Stuff meant for the internal workings, could be used but not intended to
 - {anything} - default value
# Bools
-  ${{\textsf{\color{#DC322F}boolean\}}}\$ ``MENU_ACTIVE`` - {``true``} - If the menu is active
-  ${{\textsf{\color{#DC322F}boolean\}}}\$ ``USE_WATERMARK `` - {``true``} - If the watermark is to be used
-  ${{\textsf{\color{#DC322F}boolean\}}}\$ ``LAYER_CHANGED `` - {``false``} - If the button layer has changed this frame
# Tables
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``button_table`` - Table containing every button
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``button_table_current`` - Current button table
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``button_table_last`` - Button table from the last frame
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``button_table_table`` - Table of button selections
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``func_update_table`` - A table, that is itterated through every frame and called (needs to be a function)
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``sprite_table`` - Table containing every sprite called through ``menu_create_sprite()``
-  ${{\textsf{\color{#88ff00}table\}}}\$ ``MENU_SETTINGS`` - Table containing every menu setting