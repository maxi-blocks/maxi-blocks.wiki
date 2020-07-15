Include number input on Inspector Control for the Block.

## Files path
`'/src/components/number-control'`

## Usage
Renders axis control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import NumberControl from '../components/number-control/';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        numberExample: {
            type: 'number',
            default: 0
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <NumberControl
                    label={__('Some label', 'maxi-blocks')}
                    value={props.attributes.numberExample}
                    onChange={value => props.setAttributes({ props.attributes.numberExample: value })}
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
label | `string` | `none` | Y | Label to show on the component
className | `string` | `maxi-number-control` | N | Retrieve a class for the component
value | `number` | `none` | Y | Block property with stringified object saved value
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
min | `number` | `-999` | N | Sets the minimal posible value
max | `number` | `999` | N | Sets the maximum posible value