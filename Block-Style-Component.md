# Block styles
Include Gutenberg Extra styles options on Inspector Control for the Block.

## Files path
`'/src/components/block-styles'`

## Usage
Renders Gutenberg Extra options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { blockStyleAttributes } from '../components/block-style/index';
#Component
import { BlockStyle } from '../components/block-style/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
		...blockStyleAttributes
	},
	edit: (props) => {
	    return (
	        <InspectorControls
			<BlockStyle 
				{...props}
				firstSelectorLabel = __( 'Some Label', 'gutenberg-extra'),
				firstSelectorClassName = 'some-class',
				firstSelectorOptions = [
            				{ label: __('Option 1', 'gutenberg-extra'), value: 'option1' },
            				{ label: __('Option 2', 'gutenberg-extra'), value: 'option2' },
        ],
				secondSelectorLabel = __( 'Some label', 'gutenberg-extra'),
				secondSelectorClassName = 'some-class',
				secondSelectorOptions = [
            				{ label: __('Option 1', 'gutenberg-extra'), value: 'option1' },
            				{ label: __('Option 2', 'gutenberg-extra'), value: 'option2' },
        ],
				blockStyle = props.attributes.blockStyle,
				defaultBlockStyle = props.attributes.defaultBlockStyle,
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
`firstSelectorLabel` | `string` | `Block Style` | N | First selector input label
`firstSelectorClassName` | `string` | `gx-block-style` | N | First selector input class name
`blockStyle` | `string` | `gx-global` | Y | Block property with saved value
`onChangeBlocStyle` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`firstSelectorOptions` | `array` | `[{ label: __('Global', 'gutenberg-extra'), value: 'gx-global' },{ label: __('Dark', 'gutenberg-extra'), value: 'gx-dark' },{ label: __('Light', 'gutenberg-extra'), value: 'gx-light' },]` | N | First selector input options; default returns string such as: `gx-global`, `gx-dark`and `gz-light`
`secondSelectorLabel` | `string` | `Default Block Style` | N | Second selector input label
`secondSelectorClassName` | `string` | `gx-block-style` | N | Second selector input class name
`defaultBlockStyle` | `string` | `gx-def-light` | Y | Block property with saved value 
`onChangeDefaultBlockStyle` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`firstSelectorOptions` | `array` | `[{ label: __('Dark', 'gutenberg-extra'), value: 'gx-def-dark' },{ label: __('Light', 'gutenberg-extra'), value: 'gx-def-light' },]` | N | First selector input options; default returns a default style string such as: `gx-def-dark` and `gx-def-light`

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.