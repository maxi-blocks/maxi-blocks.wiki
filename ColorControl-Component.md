# ColorControl Component
Include color options on Inspector Control for the Block.

## Files path
`/src/components/color-control`

## Usage
Renders color control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ColorControl from '../components/color-control/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        color: {
            type: 'string'
        },
        defaultColor: {
            type: 'string',
            default: ''
        }
        gradient: {
            type: 'string'
        },
        defaultGradient: {
            type: 'string',
            default: ''
        }
        gradientAboveBackground: {
            type: 'boolean',
            deafult: false
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ColorControl
                    label={__('Some label', 'gutenberg-extra')}
                    color={props.attributes.color}
                    defaultColor={props.attributes.defaultColor}
                    onColorChange={value => props.setAttributes({props.attributes.color: value})}
                    colorIcon={someSVGIcon}
                    gradient={props.attributes.gradient}
                    defaultGradient={props.attributes.defaultGradient}
                    onGradientChange={value => props.setAttributes({ props.attributes.gradient: value })}
                    gradientAboveBackground={props.attributes.gradientAboveBackground}
                    onGradientAboveBackgroundChange={value => props.setAttributes({ props.attributes.gradientAboveBackground: value })}
                    gradientIcon={someSVGIcon}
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
label | `string` | `none` | Y | Component title to show on the block
disableColor` | Display/hide color
color | `string` | `none` | Y | Block property saved value (RGBA)
defaultColor | `string` | `''` | N | Color to retrieve in case of reseting
onColorChange | `function` | `none` | Y | Retrieve input value to be saved
colorIcon | `svg` | `iconsSettings.colorWheel` | N | Change the icon on color popover button
disableGradient | `boolean` | `false` | Display/hive gradient
gradient | `string` | `none` | Y | Block property saved value (linear-gradient)
defaultgradient | `string` | `''` | N | Gradient to retrieve in case of reseting
onGradientChange | `function` | `undefined` | Y | Retrieve input value to be saved
gradientIcon | `svg` | `iconsSettings.gradient` | Y | Change the icon on gradient popover button
disableGradientAboveBackground | `boolean` | `false` | Display/hive gradientAboveBackground
gradientAboveBackground | `boolean` | `false` | Y | Block property saved value
onGradientAboveBackgroundChange | `function` | `none` | Y | Retrieve input value to be saved