# Font Family Selector
Include a selector with GFonts options on Inspector Control for the Block.

## Files path
`'/src/components/font-family-selector'`

## Usage
Renders font family selector on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { FontFamilySelector } from '../components/font-family-selector/index';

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
	            <FontFamilySelector
	                className={'gx-font-family-selector'}
                        font={props.font}
                        onChange={(value) => props.setAttributes({ props.font: value })}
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
Name | Type | Default | Description
--- | --- | --- | ---
`className` | `string`| `gx-font-family-selector` | Modifies the main class of the element
`font` | `string`| `inherit` | Main font for the element
`onClick` | `function`| `''` | A function that receives the value of the input.

