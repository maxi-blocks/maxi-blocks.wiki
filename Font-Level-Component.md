# Font Level
Include a selector with headers options on Inspector Control for the Block.

## Files path
`'/src/components/font-level'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { FontLevel } from '../components/font-level/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    titleLevel: {
            type: 'string',
            default: 'h2'
        },
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <FontLevel
                    label={__('Title level', 'gutenberg-extra')}
                    className="some-class"
                    options={
                        [
                            { label: 'Option 1', value: 'option1' },
                            { label: 'Option 2', value: 'option2' },
                        ]
                    }
                    value={props.attributes.titleLevel}
                    onChange={value => props.setAttributes({ props.attributes.titleLevel: value })}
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
`label` | `string`| `''` | Y | Modifies the main label of the element
`className` | `string` | `gx-title-level` | N | Selector input class name
`options` | `array` | `[{ label: 'H1', value: 'h1' },{ label: 'H2', value: 'h2' },{ label: 'H3', value: 'h3' },{ label: 'H4', value: 'h4' },{ label: 'H5', value: 'h5' },{ label: 'H6', value: 'h6' },]` | N | Selector that, by default, returns a value such as: `H1`, `H2`, `H3`, `H4`, `H5`and `H6`
`value` | `string` | `''` | Y | Block property with saved value
`onChange` | `function`| `''` | Y | A function that receives the value of the input on headers level