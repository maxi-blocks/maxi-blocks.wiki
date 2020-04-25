# Alignment Control
Include alignment options on Inspector Control for the Block.

## Files path
`'/src/components/alignment-control'`

## Usage
Renders alignment options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import AlignmentControl from '../components/alignment-control';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        alignmentExample: {
            type: 'string',
            default: 'left'
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <AlignmentControl
                    value={prop.attributes.alignmentExample}
                    onChange={value => prop.setAttributes({alignmentExample: value})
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
`value` | `string` | `none` | Y | Block property with saved value. Values are: left, center, right and justify
`onChange` | `function` | `none` | Y | A function that receives the value of the input on headers level
`disableLeft` | `boolean` | `false` | N | Disables left button
`disableCenter` | `boolean` | `false` | N | Disables center button
`disableRight` | `boolean` | `false` | N | Disables right button
`disableJustify` | `boolean` | `false` | N | Disables justify button