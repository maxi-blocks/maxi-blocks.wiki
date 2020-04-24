# Font Level control
Include a selector with headers options on Inspector Control for the Block.

## Files path
`'/src/components/font-level-control'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import FontLevelControl from '../components/font-level-control';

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
                    disableP
                    value={props.attributes.titleLevel}
                    onChange={value => props.setAttributes({ props.attributes.titleLevel: value })}
                    fontOptions={props.attributes.someFontOptions}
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
`value` | `string` | `''` | Y | Block property with saved value
`onChange` | `function`| `''` | Y | A function that receives the value of the input on headers level
`disableP, disableH1...` | `boolean` | `false` | N | Disable some font level from the options
`fontOptions` | `string` | `none` | N | In case the object targeted is under the scope of TypographyControl, this option make them compatible and to don't lose the changes done