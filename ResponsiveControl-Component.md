Include responsive breakpoints options on Inspector Control for the Block.

## Files path
`'/src/components/responsive-control'`

## Usage
Renders ResponsiveControl on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ResponsiveControl from '../components/responsive-control/';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    // There are no attributes because breakpoints is a common attribute
    edit: (props) => {
        return (
            <InspectorControls>
                <ResponsiveControl
                    breakpoints={props.attributes.breakpoints}
                    onChange={breakpoints => setAttributes({ breakpoints })}
                    breakpoint={props.deviceType}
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
breakpoints | `string` | `none` | Y | Block property with stringified object saved value. Breakpoints is a [common attribute](https://github.com/yeahcan/maxi-blocks/wiki/Blocks-and-MaxiBlock-component#common-attributes)
className | `string` | `maxi-opacity-control` | N | Retrieve a class for the component
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
breakpoint | `string` | `none` | Y | [Responsive stage](https://github.com/yeahcan/maxi-blocks/wiki/Responsive-and-breakpoints#devicetype)