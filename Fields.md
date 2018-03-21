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
| selector | string or array | The css selector to output styling to, for example ``'.site-header'`` |/

The ``dimensions`` and ``colorpicker`` field also support custom css properties. In that case, the selector property should be formatted as an array in the following manner: ``['selector' => '.css-selector', 'property' => 'background-color']``.

&nbsp;
## Background
The background fields displays an upload field for a custom background image, a colorpicker and some select fields to choose the repeat, attachment, size and position of your background field.

### Data structure for a background field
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

These are the unique properties of a border field.
| Key | Type | Description |
| borders | string | To have settings for all four border sides. If set to ``'all'``, it will display fields for each side. |

### Output of a border field
The data from a border is stored in the following keys

If the borders property is set to all, the data is stored under ``top``, ``right``, ``left`` and ``bottom`` keys respectively.

&nbsp;
## Boxshadow
These are the unique properties for a background field.

&nbsp;
## Button
These are the unique properties for a background field.

&nbsp;
## Checkbox
These are the unique properties for a background field.

&nbsp;
## Code
These are the unique properties for a background field.

&nbsp;
## Colorpicker
These are the unique properties for a background field.

&nbsp;
## Dimensions
These are the unique properties for a background field.

&nbsp;
## Divider
These are the unique properties for a background field.

&nbsp;
## Editor
These are the unique properties for a background field.

&nbsp;
## Export
These are the unique properties for a background field.

&nbsp;
## Heading
These are the unique properties for a background field.

&nbsp;
## Icons
These are the unique properties for a background field.

&nbsp;
## Input
These are the unique properties for a background field.

&nbsp;
## Location
These are the unique properties for a background field.

&nbsp;
## Media
These are the unique properties for a background field.

&nbsp;
## Radio
These are the unique properties for a background field.

&nbsp;
## Repeatable
These are the unique properties for a background field.

&nbsp;
## Select
These are the unique properties for a background field.

&nbsp;
## Slider
These are the unique properties for a background field.

&nbsp;
## Textarea
These are the unique properties for a background field.

&nbsp;
## Typography
These are the unique properties for a background field.