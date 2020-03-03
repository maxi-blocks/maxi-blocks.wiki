# Block border
Include border options on Inspector Control for the Block.

## Files path
`'/src/components/block-styles'`

## Usage
Renders border options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { blockBorderAttributes } from '../components/block-border/index';
#Component
import { BlockBorder } from '../components/block-border/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
		...blockBorderAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <BlockBorder {...props}/>
	        </InspectorControls>
	    )
	}
	save: () => {
	    return null;
	}
} );
```

## Props
!!! this table is unfinished

Name | Type | Default | Description
--- | --- | --- | ---
`blockBorderColor` | `string`| `''` | Returns an hex of the color border
`borderType` | `string`| `none` | Returns one of the next options: `None`,`Dotted`,`Dashed`,`Solid`,`Double`,`Groove`,`Ridge`,`Inset`,`Outset`.
`borderRadius` | `number` | 0 | Return a general radius for all corners
`borderRadiusBottomRight` | `number` | 0 | Return a radius for the bottom right corner
`borderRadiusBottomLeft` | `number` | 0 | Return a radius for the bottom left corner
`borderRadiusTopLeft` | `number` | 0 | Return a radius for the top left corner
`borderRadiusTopRight` | `number` | 0 | Return a radius for the top right corner
`borderRadiusSize` | `number` | 0 | ???
`borderRadiusBottomRightTablet` | `number` | 0 | Return a radius for the bottom right corner on tablet device
`borderRadiusBottomLeftTablet` | `number` | 0 | Return a radius for the bottom left corner on tablet device
`borderRadiusTopLeftTablet` | `number` | 0 | Return a radius for the top left corner on tablet device
`borderRadiusTopRightTablet` | `number` | 0 | Return a radius for the top right corner on tablet device
`borderRadiusBottomRightMobile` | `number` | 0 | Return a radius for the bottom right corner on mobile devices
`borderRadiusBottomLeftMobile` | `number` | 0 | Return a radius for the bottom left corner on mobile devices
`borderRadiusTopLeftMobile` | `number` | 0 | Return a radius for the top left corner on mobile devices
`borderRadiusTopRightMobile` | `number` | 0 | Return a radius for the top right corner on mobile devices
`borderRadiusSyncUnits` | `number` | 0 | ???
`borderRadiusSyncUnitsTablet` | `number` | 0 | ???
`borderRadiusSyncUnitsMobile` | `number` | 0 | ???
