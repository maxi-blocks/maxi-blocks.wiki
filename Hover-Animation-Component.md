# Hover Animation
Include a hover animation options on Inspector Control for the Block.

## Files path
`'/src/components/hover-animation'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { hoverAnimationAttributes } from '../components/hover-animation/index';
#Component
import { HoverAnimation } from '../components/over-animation/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...hoverAnimationAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <HoverAnimation {...props}/>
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
`hoverAnimation` | `string`| `none` | Defines the type of hover animation, such as: `None` and `Other`
`hoverAnimationDuration` | `string` | `normal` | Defines the duration of the hover animation, such as: `Shorter`, `Short`, `Normal`, `Long` and `Longer`