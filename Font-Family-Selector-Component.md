# Font Family Selector
Include a selector with GFonts options on Inspector Control for the Block.

## Files path
`'/src/components/font-family-selector'`

## Usage
Please, refer to TypographyControl to have an example of how implement this component.
Renders font family selector on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import FontFamilySelector from '../components/font-family-selector/index';

registerBlockType( 'maxi-blocks/example-block', {
	title: __('Example block', 'maxi-blocks'),
	icon: icon,
	category: 'maxi-blocks',
	attributes: {
	    ...
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <FontFamilySelector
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
`className` | `string`| `` | Modifies the main class of the element
`font` | `string`| `inherit` | Main font for the element
`onClick` | `function`| `''` | A function that receives the value of the input.