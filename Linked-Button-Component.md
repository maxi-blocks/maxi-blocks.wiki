# Linked Button
Include a editable button with external link options on editor for the Block.

## Files path
`'/src/components/linked-button'`

## Usage
Renders a button on editor with link options:
```jsx
const { __ } = wp.i18n;
const { registerBlockType } = wp.blocks;

#Component
import LinkedButton from '../components/linked-button';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        buttonText: {
            type: 'string'
        },
        buttonLink: {
            type: 'string',
        }
    },
    edit: (props) => {
        return (
            <LinkedButton 
                placeholder={__('Some text', 'gutenberg-extra')}
                buttonText={props.attributes.buttonText}
                onTextChange={value => props.setAttributes({props.attributes.buttonText = value})}
                externalLink={props.attributes.buttonLink}
                onLinkChange={value => props.setAttributes({props.attributes.buttonLink = value})}
                settings = {[
                    {
                        id: 'opensInNewTab',
                        title: 'Open in new tab',
                    },
                    {
                        id: 'someSetting',
                        title: 'Some setting',
                    },
                ]}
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
`className` | `string` | `"gx-externalbutton-control"` | N | Defines the class to show on the element
`placeholder` | `string` | `'External Link'` | N | Defines the placeholder to show on the element
`buttonText` | `string` | `none` | Y | Value to show on the button
`onTextChange` | `function` | `none` | Y | A function that receives the value of the button input
`externalLink` | `string` | `none` | Y | Value to save links on the button
`onLinkChange` | `function` | `none` | Y | A function that receives the value of the button input
`settings` | `array` | `[]` | N | Retrieve different options for the component
