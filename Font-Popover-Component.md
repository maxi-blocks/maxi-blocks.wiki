# Font Popover
Include a popover that shows all font options on Inspector Control for the Block.

## Files path
`'/src/components/font-popover'`

## Usage
Renders a popover with font options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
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
            fontFamily: {
                type: 'string',
                default: 'default'
            },
            fontSizeUnit: {
                type: 'string',
                default: 'px',
            },
            fontSize: {
                type: 'number',
            },
	},
	edit: (props) => {
        return (
            <InspectorControls>
                <FontPopover
                    className = 'some-class'
                    classNamePopover = 'some-class'
                    title={__('Title Typography', 'gutenberg-extra')}
                    buttonText='some-button-text'
                    font={props.attributes.fontFamily}
                    onFontFamilyChange={value => { props.setAttributes({ props.attributes.fontFamily: value }); }}
                    fontSizeUnit={props.attributes.fontSizeUnit}
                    onFontSizeUnitChange={value => props.setAttributes({ props.attributes.fontSizeUnit: value })}
                    fontSize={props.attributes.props.attributes.fontSize}
                    onFontSizeChange={value => props.setAttributes({ props.attributes.fontSize: value })}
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
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`className` | `string`| `none` | N | Modifies the main class of the element
`classNamePopover` | `string`| `"gx-popover gx-fontpopover"` | N | Modifies the popover main class of the element
`title` | `string`| `none` | Y | Main title for the element
`buttonText` | `string`| `Typography` | N | Modifies the text of the button on the element
`font` | `string`| `default` | Y | Block property with saved value
`onFontFamilyChange` | `function` | `none` | Y | A function that receives the value of the input on font family selector
`FontSizeUnit` | `string` | `none` | Y | Block property with saved value with different units such as: `PX`, `EM`, `VW` and `%`
`onFontSizeUnitChange` | `function`| `none` | Y | A function that receives the value of the input on font size unit
`fontSize` | `number` | `none` | Y | Block property with saved value
`onFontSizeChange` | `function` | `none` | Y | A function that receives the value of the input on font size

