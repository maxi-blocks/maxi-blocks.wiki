# Link Options
Include link options on Inspector Control for the Block.

## Files path
`'/src/components/ink-optionsl'`

## Usage
Renders different options for linking on Inspector Control:
```jsx
const {
    InspectorControls,
} = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { linkOptionslAttributes } from '../components/size-control/index';
#Component
import { LinkOptions } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
	attributes: {
	    ...linkOptionsAttributes,
    	    linkTitle: {
        	 type: 'string',
    	    },
	},
	edit: (props) => {
	    /** IMPORTANT: linkOptions is a stringified Object saved as String, so it needs to be parse
	    before using it. Same on the Save part of the block **/
	    const linkOptions = JSON.parse(props.attributes.linkOptions)
	    return (
                <LinkOptions
                    label={__("Link's Title", 'gutenberg-extra')}
                    value={link}
                    onChangeLink={value => setAttributes({ link: value })}
                    linkOptions={linkOptions}
                    onChangeOptions={value => { setAttributes({ linkOptions: value }); }}
                />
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
`label` | `string` | `''` | Y | Defines the label to show on the element
`value` | `string` | `''` | Y | Defines the URL to use on the element
`onChangeLink` | `function` | `''` | Y | A function that receives the value of the link input
`linkOptions` | `string` | `'{"opensInNewWindow":false,"addNofollow":false,"addNoopener":false,"addNoreferrer":false,"addSponsored":false,"addUgc":false}'` | Y | Stringified object as a string that return all the options for the link such as: `openinnewwindow`, `nofollow`, `noreferrer`, `sponsored` and udg`.
`onChangeOptions` | `function` | `''` | Y | A function that receives stringified object value of the different link options