# Image Crop
Include an image crop panel on components inside Inspector Control for the Block.

## Files path
`'/src/components/image-crop'`

## Usage
Renders image crop options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { ImageCrop } from '../components/image-crop';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        mediaID: {
            type: 'number'
        },
        cropOptions: {
            type: 'string',
            default: '{"image":{"source_url":"","width":"","height":""},"crop":{"unit":"","x":"","y":"","width":"","height":"","scale":""}}'
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImageCrop
                    mediaID={props.attributes.mediaID}
                    cropOptions={JSON.parse(props.attributes.cropOptions)}
                    onChange={cropOptions => props.setAttributes({cropOptions})
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: cropOptions
```jsx
{
    "image": {
        "source_url": "",
        "width": "",
        "height": ""
    },
    "crop": {
        "unit": "",
        "x": "",
        "y": "",
        "width": "",
        "height": "",
        "scale": ""
    }
}
````
## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`mediaID` | `number` | `none` | Y | Image ID of default image to be cut
`cropOptions` | `object` | `none` | Y | Object with crop settings
`onChange` | `function` | `none` | Y | Returns crop settings ready to be saved

## Some considerations
1. ImageCrop will automatically create a new image on last WP Upload folder.
2. In case of modifying the cropping of the image, ImageCrop will delete the old cropped image and generate a new one.
3. In case the block that contains ImageCrop is delete, ImageCrop will delete cropped image too.
4. In case the image is changed from the uploader and prop 'mediaID' is modified, old cropped image will be delete.