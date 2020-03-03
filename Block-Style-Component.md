# Block styles
Include Gutenberg Extra styles options on Inspector Control for the Block.

## Files path
`'/src/components/block-styles'`

## Usage
Renders Gutenberg Extra options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { blockStyleAttributes } from '../components/block-style/index';
#Component
import { BlockStyle } from '../components/block-style/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
		...blockStyleAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <BlockStyle {...props}/>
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
`blockStyle` | `string` | `gx-global` | Returns a style string such as: `gx-global`, `gx-dark`and `gz-light``
`defaultBlockStyle` | `string` | `gx-def-light` | Returns a default style string such as: `gx-def-dark` and `gx-def-light`