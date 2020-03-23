# Custom CSS
Include custom CSS options on Inspector Control for the Block.

## Files path
`'/src/components/custom-css'`

## Usage
Renders custom CSS options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { customCSSAttributes } from '../components/block-border/index';
#Component
import { CustomCSS } from '../components/block-border/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
		...customCSSAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <CustomCSS {...props}/>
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
`extraClassName` | `string`| `''` | Y | Returns extra classes for the element
`onChangeExtraClassName` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`extraStyles` | `string`| `''` | Y | Returns inline styles for the element
`onChangeExtraStyles` | `function` | `undefined` | N(*) | Retrieve input value to be saved

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.