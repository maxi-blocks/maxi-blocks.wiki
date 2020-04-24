# Hover Animation Control
Include a hover animation options on Inspector Control for the Block.

## Files path
`'/src/components/hover-animation-control'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import HoverAnimationControl from '../components/hover-animation-control';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        hoverAnimation: {
            type: 'string',
            default: 'none',
        },
        hoverAnimationDuration: {
            type: 'string',
            default: 'normal',
        },
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <HoverAnimation 
	                hoverAnimation={hoverAnimation}
                    onChangeHoverAnimation={hoverAnimation => setAttributes({ hoverAnimation })}
                    hoverAnimationDuration={hoverAnimationDuration}
                    onChangeHoverAnimationDuration={hoverAnimationDuration => setAttributes({ hoverAnimationDuration })}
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
`hoverAnimation` | `string`| `none` | Y | Block property with saved value
`onChangeHoverAnimation` | `function` | `undefined` | N | Retrieve input value to be saved
`hoverAnimationOptions` | `array` | `[{ label: __('None', 'gutenberg-extra'), value: 'none' },{ label: __('Other', 'gutenberg-extra'), value: 'other' },]` | N | Input selector with default options such as: `None` and `Other`
`hoverAnimationDuration` | `string` | `normal` | Y | Block property with saved value
`onChangeHoverAnimationDuration` | `function` | `undefined` | N | Retrieve input value to be saved
`animationDurationOptions` | `array` | `[{ label: __('Shorter', 'gutenberg-extra'), value: 'shorter' },{ label: __('Short', 'gutenberg-extra'), value: 'short' },{ label: __('Normal', 'gutenberg-extra'), value: 'normal' },{ label: __('Long', 'gutenberg-extra'), value: 'long' },{ label: __('Longer', 'gutenberg-extra'), value: 'longer' },]` | N | Input selector with default options such as: `Shorter`, `Short`, `Normal`, `Long` and `Longer`
