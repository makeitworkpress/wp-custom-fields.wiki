WP Custom Fields allows transferring the values of the field to custom styling for Customizer, Meta and Option Fields. 

It also has some built-in functions to refresh fields for the customizer partially. It allows to dynamically add content or styling without a full refresh of the customizer preview window. 

For now, this is supported for textual content and colour picker fields. This is done by setting the ``'transfer'`` property of a field to ``'postMessage'``.

The following example of a field array changes the background colour of the element with the class 'header' while using the customizer.
```php
array(
    'default'       => '',
    'selector'      => array( 'selector' => '.header', 'property' => 'background-color' ),
    'id'            => 'new_field_value26',
    'title'         => __('Example Color', 'wp-custom-fields'),
    'description'   => __('Add an example color', 'wp-custom-fields'),
    'transport'     => 'postMessage',
    'type'          => 'colorpicker',
),
```

The following example of a field array inserts the content in the element with the class 'copyright', while using the customizer.
```php
    array(
        'default'       => '',
        'selector'      => array( 'selector' => '.copyright', 'html' => true ),
        'id'            => 'new_field_value27',
        'title'         => __('Example Content', 'wp-custom-fields'),
        'transport'     => 'postMessage',
        'type'          => 'textarea',
),
```

If the selector is not a string, it accepts the following properties:

| key | type | description |
| --- | ---- | ----------- |
| selector | string | The selector, such as ``'.site-header'``. | 
| property | string | A custom property to style, such as  ``'background-color'``. | 
| HTML | boolean | Whether to output the values of a given field as HTML to the given selector. | 
| attr | string | The name of a custom attribute of to which you want to add the customizer field value. This allows changing attributes such as 'href' using partial refresh with 'postMessage' | 

If the selector key is a string, such as ``'.site-header'``, it will use the default output of the field to match it with the styles for the given selector. For example, if you have a color picker field with a selector value of ``'.site-header'``, it will result in the following styling rule: ``'.site-header { color: $fieldValue; }'``. 