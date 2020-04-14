# Mini Size
Include options for one concrete size on Inspector Control for the Block.

## Files path
`'/src/components/mini-size-control'`

## Usage
Renders options for one concrete size on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { MiniSizeControl } from '../components/mini-size-control/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        sizeExampleUnit: {
            type: 'string',
            default: 'px'
        },
        sizeExampleUnit: {
            type: 'number',
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <MiniSizeControl 
                    label={__("Example", 'gutenberg-extra')}
                    unit={props.attributes.sizeExampleUnit}
                    onChangeUnit={value => props.setAttributes({props.attributes.sizeExampleUnit: value})}
                    value={props.attributes.sizeExample}
                    onChangeValue={value => props.setAttributes({props.attributes.sizeExample: value})}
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
`label` | `string` | `none` | Y | Defines the label for component
`unit` | `string`| `none` | Y | Defines the unit to use
`onChangeUnit` | `function` | `undefined` | Y | Retrieve input value to be saved
`value` | `number`| `''` | Y | Defines the value of the size
`onChangeValue` | `function` | `undefined` | Y | Retrieve input value to be saved
`minMaxSettings` | `object` | `{'px': {min: 0,max: 999},'em': {min: 0,max: 999},'vw': {min: 0,max: 999},'%': {min: 0,max: 999}}` | N | Sets the range min and max values for every measure value