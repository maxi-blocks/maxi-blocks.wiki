# Font Popover
Include a popover that shows all font options on Inspector Control for the Block.

## Files path
`'/src/components/font-popover'`

## Usage
Renders a popover with font options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { FontPopover } from '../components/font-popover/index';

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
	            <FontPopover
                    title={__('Title Typography', 'gutenberg-extra')}
                    font={titleFontFamily}
                    onFontFamilyChange={value => { setAttributes({ titleFontFamily: value }); }}
                    fontSizeUnit={fontSizeTitleUnit}
                    onFontSizeUnitChange={value => setAttributes({ fontSizeTitleUnit: value })}
                    fontSize={fontSizeTitle}
                    onFontSizeChange={value => setAttributes({ fontSizeTitle: value })}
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
`classNamePopover` | `string`| `` | Modifies the popover main class of the element
`title` | `string`| `''` | Main title for the element
`buttonText` | `string`| `Typography` | Modifies the text of the button on the element
`font` | `string`| `inherit` | Main font for the element
`onFontFamilyChange` | `function`| `''` | A function that receives the value of the input on font family selector
`FontSizeUnit` | `string` | `''` | Retrieve different units such as: `PX`, `EM`, `VW` and `%`
`onFontSizeUnitChange` | `function`| `''` | A function that receives the value of the input on font size unit
`fontSize` | `number` | `''` | Main font size for the element
`onFontSizeChange` | `function` | `''` | A function that receives the value of the input on font size

