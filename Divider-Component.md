# Divider
Include a customizable divider on the Block.

## Files path
`'/src/components/divider'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const { registerBlockType } = wp.blocks;

#Attributes
import { dividerAttributes} from '../components/divider/index';
#Component
import { Divider} from '../components/divider/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...dividerAttributes
	},
	edit: (props) => {
	    return (
	         <Divider {...props}/>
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
`dividerWidth` | `number`| `0` | Defines the width of the divider 
`dividerWidthUnit` | `string` | `px` | Defines the width unit of divider, such as: `px`, `vw`, `em`, `%`
`dividerColor` | `string` | none | Defines the color of the divider
`dividerHeightUnit` | `string` | `px` | Defines the height unit of divider, such as: `px`, `vw`, `em`, `%`
`dividerOrder` | `number` | 0 | Defines the position of the divider using flexbox `order` attribute
`dividerThicknessUnit` | `string` | `px` | Defines the thickness unit of the divider
`dividerThickness` | `number` | 1 | Defines the thickness of the divider
`isHidden` | `boolean` | `false` | Defines whether the divider is displayed or not
`dividerAlignment` | `string` | `auto` | Defines the divider alignment such as `left`, `center` or `right` uses `margin` property
`isRounded` | `boolean` | `false` | Defines whether the divider should have rounded corners or not. It uses `border-radius` property.