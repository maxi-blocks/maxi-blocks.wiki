# Hover Animation
Include a hover animation options on Inspector Control for the Block.

## Files path
`'/src/components/hover-animation'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { hoverAnimationAttributes } from '../components/hover-animation/index';
#Component
import { HoverAnimation } from '../components/over-animation/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...hoverAnimationAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <HoverAnimation 
	                {...props}
                    hoverAnimationLabel ={__("Some label", 'gutenberg-extra' )}
                    hoverAnimationClassName="some-class"
                    hoverAnimation={props.attributes.hoverAnimation}
                    hoverAnimationOptions={[
                        { label: __('Option 1', 'gutenberg-extra'), value: 'option1' },
                        { label: __('Option 2', 'gutenberg-extra'), value: 'option2' },
                    ]}
                    animationDurationLabel={__("Some label", 'gutenberg-extra'),
                    animationDurationClassName="some-class"
                    hoverAnimationDuration={props.attributes.hoverAnimationDuration}
                    animationDurationOptions={[
                        { label: __('Option 1', 'gutenberg-extra'), value: 'option1' },
                        { label: __('Option 2', 'gutenberg-extra'), value: 'option2' },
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
`hoverAnimationLabel` | `string` | `Hover Animation` | N | Selector input label
`hoverAnimationClassName` | `string` | `gx-hover-animation` | N | Selector input class name
`hoverAnimation` | `string`| `none` | Y | Block property with saved value
`onChangeHoverAnimation` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`hoverAnimationOptions` | `array` | `[{ label: __('None', 'gutenberg-extra'), value: 'none' },{ label: __('Other', 'gutenberg-extra'), value: 'other' },]` | N | Input selector with default options such as: `None` and `Other`
`animationDurationLabel` | `string` | `Animation Duration` | N | Selector input label
`animationDurationClassName` | `string` | `gx-hover-animation-duration` | N | Selector input class name
`hoverAnimationDuration` | `string` | `normal` | Y | Block property with saved value
`onChangeHoverAnimationDuration` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`animationDurationOptions` | `array` | `[{ label: __('Shorter', 'gutenberg-extra'), value: 'shorter' },{ label: __('Short', 'gutenberg-extra'), value: 'short' },{ label: __('Normal', 'gutenberg-extra'), value: 'normal' },{ label: __('Long', 'gutenberg-extra'), value: 'long' },{ label: __('Longer', 'gutenberg-extra'), value: 'longer' },]` | N | Input selector with default options such as: `Shorter`, `Short`, `Normal`, `Long` and `Longer`

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.

# Block properties or subelement block properties
This block has default attributes ready for being used on case of being used in the general block. The way it would look on code would be:

```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { hoverAnimationAttributes } from '../components/hover-animation/index';
#Component
import { HoverAnimation } from '../components/hover-animation/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
		...hoverAnimationAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <HoverAnimation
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
import { hoverAnimationAttributes } from '../components/hover-animation/index';
#Component
import { HoverAnimation } from '../components/hover-animation/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        hoverAnimationExample: {
            type: 'string',
            default: 'none',
        },
        hoverAnimationDurationExample: {
            type: 'string',
            default: 'normal',
        },
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BlockBorder 
                    hoverAnimation={props.attributes.hoverAnimationExample}
                    hoverAnimationDuration={props.attributes.hoverAnimationDurationExample}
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