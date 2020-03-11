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

Name | Type | Default | Description
--- | --- | --- | ---
`blockBorderColor` | `string`| `''` | Returns an hex of the color border
`borderType` | `string`| `none` | Returns one of the next options: `None`,`Dotted`,`Dashed`,`Solid`,`Double`,`Groove`,`Ridge`,`Inset`,`Outset`.
`borderRadius` | 'string` | `'{"label":"Border radius","unit":"px","max":"1000","desktop":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"tablet":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"mobile":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true}}'` | Stringified object that contains all the information for the attribute
`borderWidth` | 'string` | `'{"label":"Border width","unit":"px","max":"1000","desktop":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"tablet":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"mobile":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true}}'` | Stringified object that contains all the information for the attribute