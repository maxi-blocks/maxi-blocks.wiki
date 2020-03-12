# Link Options
Include link options on Inspector Control for the Block.

## Files path
`'/src/components/link-options'`

## Usage
Renders different options for linking on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { linkOptionsAttributes } from '../components/size-control/index';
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
        /** IMPORTANT: linkOptions is a stringified Object saved as String, so it needs to be parse before using it. Same on the Save part of the block **/
        const linkOptions = JSON.parse(props.attributes.linkOptions)
        return (
                <LinkOptions
                    label={__("Some title", 'gutenberg-extra')}
                    value={props.attributes.link}
                    onChangeLink={value => props.setAttributes({ props.attributes.link: value })}
                    linkOptions={props.attributes.linkOptions}
                    onChangeOptions={value => { props.setAttributes({ props.attributes.linkOptions: value }); }}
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
`label` | `string` | `none` | Y | Defines the label to show on the element
`value` | `string` | `''` | Y | Defines the URL to use on the element
`onChangeLink` | `function` | `none` | Y | A function that receives the value of the link input
`linkOptions` | `string` | `'{"opensInNewWindow":false,"addNofollow":false,"addNoopener":false,"addNoreferrer":false,"addSponsored":false,"addUgc":false}'` | Y | Stringified object as a string that return all the options for the link such as: `openinnewwindow`, `nofollow`, `noreferrer`, `sponsored` and udg`.
`onChangeOptions` | `function` | `none` | Y | A function that receives stringified object value of the different link options

# Block properties or multiple elements
This block has default attributes ready for being used on case of being used in the general block or just once in the block. The way it would look on code would be is on the previos and first example
If instead of this general block component is needed and wandering to use the component to reach on the scope another subelement on the block, block has to content specific attributes for this subelement as the component need to be fulfilled with them. It should look like this:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { linkOptionsAttributes } from '../components/size-control/index';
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
        linkExample: {
            type: 'string',
        },
        linkOptionsExample: {
            type: 'string',
            default: '{"opensInNewWindow":false,"addNofollow":false,"addNoopener":false,"addNoreferrer":false,"addSponsored":false,"addUgc":false}',
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <LinkOptions
                    label={__("Some title", 'gutenberg-extra')}
                    value={props.attributes.linkExample}
                    onChangeLink={value => setAttributes({ props.attributes.linkExample: value })}
                    linkOptions={props.attributes.linkOptionsExample}
                    onChangeOptions={value => { props.setAttributes({ props.attributes.linkOptionsExample: value }); }}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```