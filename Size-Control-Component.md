# Size Control
Include options for block width and height on Inspector Control for the Block.

## Files path
`'/src/components/size-control'`

## Usage
Renders a selector with image position options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { sizeControlAttributes } from '../components/size-control/index';
#Component
import { SizeControl } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...sizeControlAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <SizeControl {...props}/>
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
`maxWidthUnit` | `string`| `px` | Defines the unit to use on max-width
`maxWidth` | `number`| `''` | Defines the max-width size
`WidthUnit` | `string`| `px` | Defines the unit to use on width
`Width` | `number`| `''` | Defines the width size
`minWidthUnit` | `string`| `px` | Defines the unit to use on min-width
`minWidth` | `number`| `''` | Defines the min-width size
`maxHeightUnit` | `string`| `px` | Defines the unit to use on max-height
`maxHeight` | `number`| `''` | Defines the max-height size
`HeightUnit` | `string`| `px` | Defines the unit to use on height
`Height` | `number`| `''` | Defines the height size
`minHeightUnit` | `string`| `px` | Defines the unit to use on min-height
`minHeight` | `number`| `''` | Defines the min-height size