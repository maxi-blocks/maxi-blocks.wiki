# Popover Control
Include popover control on Inspector Control for the Block.

## Files path
`'/src/components/popover-control'`

## Usage
Renders popover control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import PopoverControl from '../components/popover-control/';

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
                    showReset
                    onReset={someFunction}
                    popovers={[
                        {
                            content: (
                                <h1>
                                    Some content for Popover button 1
                                </h1>
                            ),
                            icon: {someSVGforButton1},
                            classNamePopover="some-class-for-popover-1"
                        },
                        {
                            content: (
                                <h1>
                                    Some content for Popover button 2
                                </h1>
                            ),
                            icon: {someSVGforButton1},
                            classNamePopover="some-class-for-popover-2"
                        }
                    ]}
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
`className` | `string` | `gx-popover-control` | N | Retrieve class
`showReset` | `boolean` | `undefined` | N | Displays reset button
`onReset` | `function` | `none` | N(*) | Action on reset button click
`popovers` | `array` | `none` | Y | Array that contains, as objects, each one of the popovers to open. Each object contains the next 3 things props: `content`, `icon` and `classNamePopover`.
`classNamePopover` | `string` | `'gx-popover'` | N | Retrieve class for the popover popup
`content` | `object` | `none` | Y | Retrieves the content to show in the popup
`icon` | `SVG` | `iconSettings.advance` | N | Button icon

(*) onReset function is necessary if `showReset` is active.