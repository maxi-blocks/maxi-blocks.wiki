__This components is just a prototype, please follow #41 in order to contribute__
# Box Shadow
Include color options on Inspector Control for the Block.

## Files path
`'/src/components/color-control'`

## Usage
Renders color control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { ColorControl } from '../components/color-control/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        color: {
            type: 'string'
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ColorControl
                    label={__('Some label', 'gutenberg-extra')}
                    color={props.attributes.color}
                    onChange={value => props.setAttributes({props.attributes.color: value})}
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
label | `string` | `none` | Y | Component title to show on the block
color | `string` | `none` | Y | Block property saved value (RGBA)
onChange | `function` | `undefined` | Y | Retrieve input value to be saved