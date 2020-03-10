# Block styles
Include Gutenberg Extra gradient options on Inspector Control for the Block.

## Files path
`'/src/components/gradient-picker'`

## Usage
Renders Gutenberg Extra options on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { GradientPickerPopover } from '../components/gradient-picker/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
		backgroundGradient: {
        		type: 'string',
        		default: "",
    		},
    		defaultPalette: {
        		type: 'array',
        		default: [
            			{ offset: '0.00', color: 'rgb(238, 55, 11)' },
            			{ offset: '1.00', color: 'rgb(126, 32, 34)' }
        		]
   	 	},
	},
	edit: (props) => {
            const {
                backgroundGradient,
		defaultPalette
            } = props.attributes
	    return (
	        <InspectorControls>
	            <GradientPickerPopover
			palette={defaultPalette}
			onPaletteChange={ ( value ) => {
			props.setAttributes({defaultPalette: value});
				let colors = [];
				Object.values(value).map(key =>
					colors.push(key.color)
				);
				props.setAttributes({backgroundGradient: colors});
			} }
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
`backgroundGradient` | `string` | `""` | Returns a style string such as: colors joined with semicolon (,)
`defaultPalette` | `array` | ```` 
        [
            { offset: '0.00', color: 'rgb(238, 55, 11)' },
            { offset: '1.00', color: 'rgb(126, 32, 34)' }
        ]``` | Returns a default color array 