# Block border
Include responsive inputs on Inspector Control for the Block. 
This component creates its own `<style>` element on the HTML skeleton, so its styles doesn't need to be attached on the block.

## Files path
`'/src/components/dimensions-control/index'`

## Usage
Renders border options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes [Default attributes: margin and padding]
import { dimensionsControlAttributesPadding } from '../components/dimensions-control/attributes';
import { dimensionsControlAttributesMargin } from '../components/dimensions-control/attributes';

#Component
import { DimensionsControl } from '../components/dimensions-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
		...dimensionsControlAttributesPadding
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <DimensionsControl
                    value={props.attributes.padding}
                    onChange={value => props.setAttributes({props.attributes.padding: value})}
                    target="some-element"
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: value
Value should content a class with next structure:
```jsx
{
    "label": "example",
    "unit": "px",
    "min": "none", // Write "none" if you want to allow infinite negative values or don't add if you want 0
    "max": 1000, // Don't add if you want infinite value
    "desktop": {
        "valueTop": 0,
        "valueRight": 0,
        "valueBottom": 0,
        "valueLeft": 0,
        "sync": true
    },
        "tablet": {
        "valueTop": 0,
        "valueRight": 0,
        "valueBottom": 0,
        "valueLeft": 0,
        "sync": true
    },
        "mobile": {
        "valueTop": 0,
        "valueRight": 0,
        "valueBottom": 0,
        "valueLeft": 0,
        "sync": true
    }
}
```

All properties are necessary on the object. Properties beginning with 'value' inside `desktop`, `tablet` and `mobile` will be displayed as CSS, so they should have the proper CSS name. Ex: 'valueTop' on padding execution would be 'padding-top'.

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`value` | `string` | `none` | Y | Stringified object that contains all the information for the attribute
`onChange` | `function` | `none` | Y | Function that returns the new stringified input value
`target` | `string` | `''` | N | Class name of the object inside the block that component options should affect