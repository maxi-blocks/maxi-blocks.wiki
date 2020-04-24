# Accordion Control 
Include accordions on Inspector Control for the Block.

## Files path
`'/src/components/accordion-control'`

## Usage
Renders accordions control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import AccordionControl from '../components/accordion-control';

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
                <AccordionControl
                    allowMultipleExpanded={false}
                    allowZeroExpanded={true}
                    preExpanded={['some-uudid']}
                    isPrimary
                    items={[
                        {
                            label: __('Some-label-1', 'gutenberg-extra'),
                            className: 'some-class',
                            content: (
                                <h1>Here the content</h1>
                            )
                        },
                        {
                            label: __('Some-label-2', 'gutenberg-extra'),
                            className: 'some-class',
                            uudid: 'some-uudid',
                            content: (
                                <h1>Here the content</h1>
                            ),
                            icon: some-svg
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
className | `string` | `gx-style-tab-setting gx-accordion` | N | Retrieve a class for the component
allowMultipleExpanded | `boolean` | `true` | N | Allow more than one accordion to be open at the same time
allowZeroExpanded | `boolean` | `true` | N | Allow to have no accordion open
preExpanded | `array` | `none` | N | Allows an array that contains one or more 'uudid' of items to make them be open directly
items | `array` | `none` | Y | Contains an object for each accordion. This object has the next attributes: label, className, uudid, icon and content.
isPrimary/isSecondary | `boolean` | `false` | N | Retrieve a new class for different levels of deep on the accordion. Classes are 'is-primary' and 'is-secondary' respectivily.

## Some considerations
1. This component is based on [react-accesible-accordion](https://github.com/springload/react-accessible-accordion)