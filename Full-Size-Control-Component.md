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
import FullSizeControl from '../components/size-control/index';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        size: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <FullSizeControl 
                    size={props.attributes.size}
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
size | `string`| `none` | Y | Stringified object with values
onChange | `function` | `undefined` | N | Retrieve input value to be saved
className | `string` | `maxi-fullsize-control` | N | Classes for the component
hideWidth | `boolean` | `false` | N | Toggle between show and hide width options