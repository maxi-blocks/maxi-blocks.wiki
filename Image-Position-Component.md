# Image position
Include a selector with image position options Inspector Control for the Block.

## Files path
`'/src/components/image-position'`

## Usage
Renders a selector with image position options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { imagePositionAttributes } from '../components/image-position/index';
#Component
import { ImagePosition } from '../components/image-position/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...imagePositionAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <ImagePosition {...props}/>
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
`imagePosition` | `string`| `top` | Defines the position of the image with options such as: `Top`, `After`, `Left` and `Right`