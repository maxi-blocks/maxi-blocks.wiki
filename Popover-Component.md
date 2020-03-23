# Popover
Include popover control on Inspector Control for the Block.

## Files path
`'/src/components/popover'`

## Usage
Renders popover control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { Popover } from '../components/popover/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <PopoverControl
                    label={__('Some label', 'gutenberg-extra')}
                    className="some-class"
                    content={
                        <h1>
                            Some content
                        </h1>
                    }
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
`label` | `string`| `none` | Y | Gives a label
`className` | `string` | `''` | N | Retrieve class
`buttonText` | `string` | `''` | N | Retrieve button text
`classNamePopover` | `string` | `'gx-popover'` | N | Retrieve class for the popover popup
`content` | `object`| `none` | Y | Retrieves the content to show in the popup
