Include margin/padding options on Inspector Control for the Block.

## Files path
`'/src/components/margin-padding-control'`

## Usage
Renders axis control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import MarginPaddingControl from '../components/margin-padding-control/';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        marginExample: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <MarginPaddingControl
                    values={props.attributes.marginExample}
                    onChange={value => props.setAttributes({ props.attributes.backgroundControlExample: value })}
                    breakpoint={deviceType}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop
Check main object on [AxisControl](https://github.com/yeahcan/maxi-blocks/wiki/AxisControl-Component#main-prop)

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
className | `string` | `maxi-axis-control` | N | Retrieve a class for the component
values | `string` | `none` | Y | Block property with stringified object saved value
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
disableImage/disableVideo | `boolean` | `false` | N | Toggle image/video options
breakpoint | `string` | `none` | Y | [Responsive stage](https://github.com/yeahcan/maxi-blocks/wiki/Responsive-and-breakpoints#devicetype)