# Box Shadow
Include box shadow options on Inspector Control for the Block.

## Files path
`'/src/components/box-shadow'`

## Usage
Renders popover control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { BoxShadow } from '../components/box-shadow/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        boxShadowExample: {
            type: 'string',
            default: '{"label":"Box Shadow","shadowColor": "", "shadowHorizontal": "0", "shadowVertical": "0", "shadowBlur": "0", "shadowSpread": "0"}',
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BoxShadow 
                    boxShadowOptions={boxShadowExample}
                    onChange={value => props.setAttributes({props.attributes.boxShadowExample: value})}
                    target="some-target"
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

#Main prop: boxShadowOptions
```jsx
{
    "label": "Box Shadow",
    "shadowColor": "",
    "shadowGradient": "",
    "shadowHorizontal": "0",
    "shadowVertical": "0",
    "shadowBlur": "0",
    "shadowSpread": "0"
}
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
boxShadowOptions | `string` | `none` | Y | Block property with stringified object saved value
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
target | `string` | `none` | N | If default, it will affect current block


## Some considerations
1. This component retrieve automatically its style on a <style> element.