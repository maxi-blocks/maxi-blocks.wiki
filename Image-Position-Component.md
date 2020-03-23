# Image position
Include a selector with image position options Inspector Control for the Block.

## Files path
`'/src/components/image-position'`

## Usage
Renders a selector with image position options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { imagePositionAttributes } from '../components/image-position/index';
#Component
import { ImagePosition } from '../components/image-position/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...imagePositionAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImagePosition 
                    {...props}
                    label = __("Some label", 'gutenberg-extra'),
                    alternativeClassName = "some-class",
                    value = props.attributes.imagePosition,
                    options = [
                        { label: __('Option 1', 'gutenbgerg-extra'), value: 'option1' },
                        { label: __('Option 2', 'gutenbgerg-extra'), value: 'option2' },
                    ],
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
`label` | `string` | `Image Position` | N | Selector input label
`alternativeClassName` | `string` | `gx-image-position` | N | Selector input class name
`value` | `string` | `top` | Y | Block property with saved value
`onChange` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`options` | `array` | `[{ label: __('Before', 'gutenbgerg-extra'), value: 'top' },{ label: __('After', 'gutenbgerg-extra'), value: 'bottom' },{ label: __('Left', 'gutenbgerg-extra'), value: 'left' },{ label: __('Right', 'gutenbgerg-extra'), value: 'right' },]` | N | Selector options, in default with options such as: `Top`, `After`, `Left` and `Right`

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.

# Block properties or subelement block properties
This block has default attributes ready for being used on case of being used in the general block or if it's just one element affected by this properties. The way it would look on code would be:

```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { imagePositionAttributes } from '../components/image-position/index';
#Component
import { ImagePosition } from '../components/image-position/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...imagePositionAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImagePosition 
                    {...props}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```
In this case the block will use the default attributes loaded from the attributes source. 
If instead of this general block component is needed and wandering to use the component to reach on the scope another subelement on the block, block has to content specific attributes for this subelement as the component need to be fulfilled with them. It should look like this:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { imagePositionAttributes } from '../components/image-position/index';
#Component
import { ImagePosition } from '../components/image-position/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        imagePositionExample: {
            type: 'string',
            default: 'top',
        },
   },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImagePosition
                    value={props.attributes.imagePositionExample}
                    setAttributes={props.setAttributes}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Some considerations
1. {...props} doesn't need to be added, although it's a good idea on general block settings. In case of being reaching a subelement, 'setAttributes' should be retrieved by the block, so can be send as a component prop (recommended) or including {...props}.
