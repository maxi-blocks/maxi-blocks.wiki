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
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <ImageControl
                    label={__('Some label', 'gutenberg-extra')}
                    className="some-class"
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
`label` | `string` | `none` | N | Retrieve a label for the component
`className` | `string` | `gx-mediauploader-control` | N | Retrieve a class for the component
`mediaID` | `number` | `none` | Y | Selected image ID
`onSelect` | `function` | `undefined` | Y | Retrieve input value to be saved as object with different values
`onRemove` | `function` | `undefined` | Y | Retrieve removing action
`onOpen` | `function` | `undefined` | Y | Retrieve an action on opening the modal for uploading an image
`onClose` | `function` | `undefined` | Y | Retrieve and action on closing the modal for uploading an image
`placeholder` | `string` | `'Set image'` | N | Placeholder text to show on the component
`extendSelector` | `object` | `none` | N | Extends content on uploader


... needs to be finish