# Font Level
Include a selector with headers options on Inspector Control for the Block.

## Files path
`'/src/components/font-level'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { FontLevel } from '../components/font-level/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <FontLevel
                    label={__('Title level', 'gutenberg-extra')}
                    value={titleLevel}
                    onChange={value => setAttributes({ titleLevel: value })}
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
`label` | `string`| `''` | Y | Modifies the main label of the element
`value` | `string` | `''` | Y | Main value such as: `H1`, `H2`, `H3`, `H4`, `H5`and `H6`
`className` | `string`| `''` | N | Adds a new class to the main class of the element
`onChange` | `function`| `''` | Y | A function that receives the value of the input on headers level


