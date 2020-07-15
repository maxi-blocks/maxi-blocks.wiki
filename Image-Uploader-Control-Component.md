# Image Uploader Control
Include image uploader on Inspector Control for the Block.

## Files path
`'/src/components/image-uploader-control'`

## Usage
Renders image uploader control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ImageUploaderControl from '../components/image-uploader-control';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        mediaID: {
            type: 'number'
        },
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImageControl
                    mediaID={props.attributes.mediaID}
                    onSelectImage={value => props.setAttributes({ props.attributes.mediaID: value.id })}
                    onRemoveImage{() => props.setAttributes({ props.attributes.mediaID: '' })}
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
className | `string` | `maxi-mediauploader-control` | N | Retrieve a class for the component
mediaID | `number` | `none` | Y | Selected image ID
onSelect | `function` | `undefined` | Y | Retrieve input value to be saved as object with different values
onRemove | `function` | `undefined` | Y | Retrieve removing action
onOpen | `function` | `undefined` | Y | Retrieve an action on opening the modal for uploading an image
onClose | `function` | `undefined` | Y | Retrieve and action on closing the modal for uploading an image
placeholder | `string` | `'Set image'` | N | Placeholder text to show on the component
extendSelector | `object` | `none` | N | Extends content on uploader
replaceButton | `string` | `Replace image` | N | Changes replace button text
removeButton | `string` | `Remove image` | N | Changes remove button text
alternativeImage | `string` | `none` | N | In case of cropping or wanting to show another image than the one has been selected
allowedTypes | `string` | `image` | N | In case is needed to be use with other media type