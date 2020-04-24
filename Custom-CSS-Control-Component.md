# Custom CSS Control
Include custom CSS options on Inspector Control for the Block.

## Files path
`'/src/components/custom-css-control'`

## Usage
Renders custom CSS options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import CustomCSSControl from '../components/custom-css-control';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    extraClassName: {
            type: 'string',
            default: ''
        },
        extraStyles: {
            type: 'string',
            default: ''
        },
	},
	edit: (props) => {
	    return (
	        <InspectorControls>
	            <CustomCSSControl
	                extraClassName={props.attributes.extraClassName}
                    onChangeExtraClassName={alue => props.setAttributes({ props.attributes.extraClassName: value })}
                    extraStyles={props.attributes.extraStyles}
                    onChangeExtraStyles={alue => props.setAttributes({ props.attributes.extraStyles: value })}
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
`extraClassName` | `string`| `''` | Y | Returns extra classes for the element
`onChangeExtraClassName` | `function` | `undefined` | N | Retrieve input value to be saved
`extraStyles` | `string`| `''` | Y | Returns inline styles for the element
`onChangeExtraStyles` | `function` | `undefined` | N | Retrieve input value to be saved
