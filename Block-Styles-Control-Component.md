# Block Styles Control
Include Gutenberg Extra styles options on Inspector Control for the Block.

## Files path
`'/src/components/block-styles-control'`

## Usage
Renders Gutenberg Extra options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import BlockStylesControl from '../components/block-style-control';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    blockStyle: {
            type: 'string',
            default: 'gx-global'
        },
        defaultBlockStyle: {
            type: 'string',
            default: 'gx-def-light'
        },
	},
	edit: (props) => {
	    return (
	        <InspectorControls
                <BlockStylesControl
                    blockStyle={props.attributes.blockStyle}
                    onChangeBlockStyle={value => props.setAttributes({ props.attributes.blockStyle: value })}
                    defaultBlockStyle={props.attributes.defaultBlockStyle}
                    onChangeDefaultBlockStyle={props.value => setAttributes({ props.attributes.defaultBlockStyle: value })}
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
`blockStyle`| `string` | `none` | Y | Input selector value
`onChangeBlockStyle` | `function` | `none` | Y | Function that retrieves value
`defaultBlockStyle`| `string` | `none` | Y | Input selector value
`onChangeDefaultBlockStyle` | `function` | `none` | Y | Function that retrieves value