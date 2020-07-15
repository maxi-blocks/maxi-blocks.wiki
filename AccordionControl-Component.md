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

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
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
                            label: __('Some-label-1', 'maxi-blocks'),
                            className: 'some-class',
                            content: (
                                <h1>Here the content</h1>
                            )
                        },
                        {
                            label: __('Some-label-2', 'maxi-blocks'),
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
className | `string` | `maxi-accordion-control` | N | Retrieve a class for the component
allowMultipleExpanded | `boolean` | `false` | N | Allow more than one accordion to be open at the same time
allowZeroExpanded | `boolean` | `true` | N | Allow to have no accordion open
items | `array` | `none` | Y | Contains an object for each accordion. This object has the next attributes: label, className, uudid, icon and content.
isPrimary/isSecondary | `boolean` | `false` | N | Retrieve a new class for different levels of deep on the accordion. Classes are 'is-primary' and 'is-secondary' respectivily.

## Some considerations
1. This component is based on [react-accesible-accordion](https://github.com/springload/react-accessible-accordion)