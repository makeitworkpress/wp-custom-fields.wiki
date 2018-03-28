WP Custom Fields supports a wide variety of fields which each have their unique properties. These are described on this page. Some fields store their data in an array of data, which is also elaborated under each field.

&nbsp;
## Customizer Fields
Customizer fields have a slightly different approach. You can find their configuration under [Adding Customizer Settings](https://github.com/makeitworkpress/wp-custom-fields/wiki/Adding-Customizer-Settings).

&nbsp;
## Sections Properties
Fields are placed in sections, which may reflect a tab or a panel in the Customizer. A section has the following properties:

| Property | Type | Description |
| -------- | ---- | ----------- |
| description | string | The description for this section |
| fields | array | **required** The array of fields belonging to this section |
| icon | string | The [material icon](https://material.io/icons/) displayed in the tab of this section, for example,``'favorite_border'`` |
| id | string | **required** The id of this section |
| tabs | boolean | To display the tab of a field. With only having one section, this can be set to false to hide the tabs. Defaults to ``true``. |
| title | string | The title of this section |

&nbsp;
## Common Field Properties
The following properties are common for each field.

| Property | Type | Description |
| -------- | ---- | ----------- |
| columns | string | The column width of this field. Accepts ``full``, ``three-fourth``, ``two-third``, ``half``, ``third``, ``fourth``. |
| default| string or array | The default values for this field. |
| description | string | The description for this field |
| id | string | **required** The id of this field |
| name | string | Optional name for this field. By default, the ``name`` is similar to the ``id``. |
| placeholder | string | Optional placeholder for this field. Supported by many field types such as input, select and textarea. |
| title | string | The title of this field |
| type | string | **required** The field type. Supports ``'background'``, ``'border'``, ``'boxshadow'``, ``'button'``, ``'checkbox'``, ``'code'``,, ``'colorpicker'``, ``'dimensions'``, ``'divider'``, ``'editor'``, ``'export'``, ``'gallery'``, ``'heading'``, ``'icons'``, ``'input'``, ``'location'``, ``'media'``, ``'radio'``, ``'repeatable'``,, ``'select'``, ``'slider'``, ``'textarea'``, ``'typography'``  |

&nbsp;
## CSS Field Properties
Some of the fields are also able to convert their data to css-styling on the front-end. Fields which support this feature are ``background``, ``boxshadow``, ``border``, ``colorpicker``, ``dimensions``, ``media`` and ``typography``.

This can be achieved to the adding the following property to a field:

| Property | Type | Description |
| --- | ---- | ----------- |
| selector | string or array | The css selector to output styling to, for example ``'.site-header'`` |/

The ``dimensions`` and ``colorpicker`` field also support custom css properties. The value of the field is then set to that given property. In that case, the selector property should be formatted as an array in the following manner: ``['selector' => '.css-selector', 'property' => 'background-color']``.

&nbsp;
## Background
The background fields displays an upload field for a custom background image, a colorpicker and some select fields to choose the repeat, attachment, size and position of your background field.

### Output of a background field
The background field stores its data in the following keys:

| Key | Description |
| --- | ----------- |
| color | The background colour value |
| upload | The attachment id for the uploaded background |
| repeat | The repeat value for the background, such as ``'no-repeat'`` |
| attachment | The attachment of the background, such as ``'fixed'`` |
| size | The size of the background, such as ``'cover'`` |
| position | The position of the background, such as ``'center top'`` |


&nbsp;
## Border
The border field displays a selection of fields in which you can define a border

### Unique Properties
These are the unique properties of a border field:

| Key | Type | Description |
| --- | ---- | ----------- |
| borders | string | To have settings for all four border sides. If set to ``'all'``, it will display fields for each side. |

### Output of a border field
The data from a border field is stored in the following keys:

| Key | Description |
| --- | ----------- |
| color | The color of the border |
| style | The style of the border, such as ``'dotted'`` |
| width | The width of the border, defined as ``['amount' => '', 'unit' => '']`` |

If the borders property is set to all, the above data is stored under ``top``, ``right``, ``left`` and ``bottom`` keys respectively.

&nbsp;
## Boxshadow
Displays a selection of fields for saving boxshadow settings.

### Output of a boxshadow field
The data from a boxshadow field is stored in the following keys:

| Key | Description |
| --- | ----------- |
| x | The x-offset of the boxshadow as a numerical value |
| y | The y-offset of the boxshadow as a numerical value  |
| blur | The blur of the boxshadow as a numerical value |
| spread | The spread of the boxshadow as a numerical value |
| type | The boxshadow type, such as ``'inset'`` |


&nbsp;
## Button
The button element allows to add a button to which you can bind a custom ajax action. This action is performed upon clicking the button.

### Unique Properties
These are the unique properties of a button field:

| Key | Type | Description |
| --- | ---- | ----------- |
| label | string | The label for the button |
| message | boolean | Whether to display a message or not. If set to true, it takes the data output from a ajax action. For exampele, it takes the message that an ajax action returns through ''wp_send_json_success()''. |
| style | string | Any additional button class supported by WordPress, such as ``button-primary`` |

The button field does not store any data by default.

&nbsp;
## Checkbox
The checkbox field renders one or more checkboxes. 

### Unique Properties
These are the unique properties of a checkbox field:

| Key | Type | Description |
| --- | ---- | ----------- |
| options | array | The checkboxes that need to be displayed. See below for the accepted format. |
| style | string | The optional style for a checkbox. Accepts ``'buttonset'`` to display the checkboxes as a set of buttons (particularly useful if you only use icons), ``'switcher'`` or ``'switcher switcher-disable'` to display the checkboxes as a switcher field |

Checkbox options need to be put in the following format. Either label or icon or optional, but one of them should be present.
```php
[
    'checkbox_id' => ['label' => 'Label for this checkbox', 'icon' => 'material_icon']
]
```

### Output of a checkbox field
The data from checkbox is stored as an array, where each key reflects the key as registered under the ``options`` property. If a checkbox is checked, such a key has a value of ``true``, otherwise it is ``false``. 

&nbsp;
## Code
Displays a code input field, using CodeMirror the format the syntax.

### Unique Properties
These are the unique properties for a code field:

| Key | Type | Description |
| --- | ---- | ----------- |
| mode | string | The [CodeMirror Language Mode](https://codemirror.net/mode/index.html). By default, this is ``'htmlmixed'``. |


### Output of a code field
The output is a string of the contents of the code field.

&nbsp;
## Colorpicker
Renders a colorpicker field, including a color opacity picker by default.

### Unique Properties
These are the unique properties of a color field:

| Key | Type | Description |
| --- | ---- | ----------- |
| alpha | boolean | If set to ``false``, removes the opacity picker to define the alpha value of the color. |

### Output of a colorpicker field
The output is a string containing the ``rgb`` or ``rgba`` value for the selected color.

&nbsp;
## Dimensions
Displays a number field with a unit select field along. By default, these units are common dimensions such as ``px``, ``em`` and so forth. 

### Unique Properties
These are the unique properties of a dimensions field:

| Key | Type | Description |
| --- | ---- | ----------- |
| borders | string | To have settings for all four sides. If set to ``'all'``, it will display fields for each side. |
| step | float | The steps in the number field of the dimension. By default, this is 1, so only whole values can be entered. If this is set to 0.1 for example, values such as 0.3 are possible. |
| units | array | Set this to a custom array of units to overwrite the default units. | 

### Output of a dimension field
The data from a border field is stored in the following keys:

| Key | Description |
| --- | ----------- |
| amount | The numerical value for the dimension |
| unit | The unit for the dimension, such as ``'px'`` |

If the borders property is set to all, the above data is stored under ``top``, ``right``, ``left`` and ``bottom`` keys respectively.

&nbsp;
## Divider
Displays a divider, which is a field width border. This field does not have unique properties nor output.

&nbsp;
## Editor
Displays a TinyMCE editor. This field does not have any unique properties.

### Output of an editor field
The output of an editor field is a string of the data stored within the editor field.

&nbsp;
## Export
Displays exportable settings and a field for importing settings.

### Unique Properties
These are the unique properties of the export field.

| Key | Type | Description |
| --- | ---- | ----------- |
| option_id | string | To option key to which your data is stored. Most times, this is equal to the ID of your group of options. If your field is a metabox, it will automatically grab the meta data where the meta key matches the option_id. |

### Output of a export field
The export field does not save any additional data, but pulls the data from your defined options ID.

&nbsp;
## Heading
Displays a heading. Useful to divide several sections of options. 

### Unique Properties
These are the unique properties of the heading field.

| Key | Type | Description |
| --- | ---- | ----------- |
| subtitle | string | Adds an optional subtitle under the heading. |

The heading does not save any data.

&nbsp;
## Icons
Adds a field in which one or more icons can be selected.

### Unique Properties
These are the unique properties of the icons field.

| Key | Type | Description |
| --- | ---- | ----------- |
| multiple | boolean | Whether one can select just one or multiple icons. |

### Output of an icons field
The data is stored either as an array with the names of the selected icons or a string with the name of one icon.

&nbsp;
## Input
Displays a plain input field. HTML5 input types are supported.

### Unique Properties
These are the unique properties of an input field.

| Key | Type | Description |
| --- | ---- | ----------- |
| max | int | The maximum value of the input field. Used for ``number`` and ``range`` input types. |
| min | int | The minimum value of the input field. Used for ``number`` and ``range`` input types. |
| step | int | The steps in which a value can be increased, for example ``1`` or ``0.1``. Used for ``number`` and ``range`` input types. |
| subtype | int | The optional HTML5 input type. Supports ``email``, ``number``, ``range``, ``tel``, ``text``, ``url``. |

### Output of an input field
The data is stored as a string.

&nbsp;
## Location
These are the unique properties of a background field.

&nbsp;
## Media
These are the unique properties of a background field.

&nbsp;
## Radio
These are the unique properties of a background field.

&nbsp;
## Repeatable
These are the unique properties of a background field.

&nbsp;
## Select
These are the unique properties of a background field.

&nbsp;
## Slider
These are the unique properties of a background field.

&nbsp;
## Textarea
These are the unique properties of a background field.

&nbsp;
## Typography
These are the unique properties of a background field.