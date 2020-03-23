# Image Settings
Include image settings on Inspector Control for the Block.

## Files path
`'/src/components/image-settings'`

## Usage
Renders popover control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { imageSettingsAttributes } from '../components/image-settings/';
#Component
import { ImageSettings } from '../components/image-settings/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...imageSettingsAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImageSettings
                    imageSettings={props.attributes.imageSettings}
                    onChange={value => props.setAttributes({ props.attributes.imageSettings: value })}
                    target="gx-image-box-image"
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

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
imageSize | `string` | `none` | Y | Block property with saved value
onChangeImageSize | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageAlignment | `string` | `none` | Y | Block property with saved value
onChangeImageAlignment | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageCaption | `string` | `none` | Y | Block property with saved value
onChangeImageCaption | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageCustomCaption | `string` | `none` | Y | Block property with saved value
onChangeImageCustomCaption | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageMaxWidthUnit | `string` | `none` | Y | Block property with saved value
onChangeImageMaxWidthUnit | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageMaxWidth | `string` | `none` | Y | Block property with saved value
onChangeImageMaxWidth | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageWidthUnit | `string` | `none` | Y | Block property with saved value
onChangeImageWidthUnit | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageWidth | `string` | `none` | Y | Block property with saved value
onChangeImageWidth | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageOpacity | `string` | `none` | Y | Block property with saved value
onChangeImageOpacity | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBackgroundColor | `string` | `none` | Y | Block property with saved value
onChangeImageBackgroundColor | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBoxShadow | `string` | `none` | Y | Block property with saved value
onChangeImageBoxShadow | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderColor | `string` | `none` | Y | Block property with saved value
onChangeImageBorderColor | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderType | `string` | `none` | Y | Block property with saved value
onChangeImageBorderType | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderRadius | `string` | `none` | Y | Block property with saved value
onChangeImageBorderRadius | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderWidth | `string` | `none` | Y | Block property with saved value
onChangeImageBorderWidth | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageOpacityHover | `string` | `none` | Y | Block property with saved value
onChangeImageOpacityHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBackgroundColorHover | `string` | `none` | Y | Block property with saved value
onChangeImageBackgroundColorHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBoxShadowHover | `string` | `none` | Y | Block property with saved value
onChangeImageBoxShadowHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderColorHover | `string` | `none` | Y | Block property with saved value
onChangeImageBorderColorHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderTypeHover | `string` | `none` | Y | Block property with saved value
onChangeImageBorderTypeHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderRadiusHover | `string` | `none` | Y | Block property with saved value
onChangeImageBorderRadiusHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
imageBorderWidthHover | `string` | `none` | Y | Block property with saved value
onChangeImageBorderWidthHover | `function` | `undefined` | N(*) | Retrieve input value to be saved
target | `string` | `''` | Y | Necessary to reach element with BorderRadius and BorderWidth

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.

## Some considerations
1. Both properties 'borderRadius' and 'borderWidth' retrieve automatically their styles on a <style> element. For more info: [+](https://github.com/yeahcan/gutenberg-extra/wiki/Block-Border-Component)