# Full Size Control
Include options for block width and height on Inspector Control for the Block.

## Files path
`'/src/components/full-size-control'`

## Usage
Renders options for block width and height on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import FullSizeControl } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        size: {
            type: 'string',
            default: JSON.stringify(/* See main prop: sizeSettings */)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <FullSizeControl 
                    sizeSettings={props.attributes.size}
                    onChange={value => props.setAttributes({ props.attributes.size: value })}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`sizeSettings` | `string`| `none` | Y | Stringified object with values
`onChange` | `function` | `undefined` | N | Retrieve input value to be saved