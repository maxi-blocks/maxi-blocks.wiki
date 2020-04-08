# Image Control
Include image uploader on Inspector Control for the Block.

## Files path
`'/src/components/image-uploader'`

## Usage
Renders image uploader control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ImageControl from '../components/image-uploader/';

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
label | `string` | `Background` | N | Retrieve a label for the component
className | `string` | `gx-background-control` | N | Retrieve a class for the component
mediaID | `number` | `none` | Y | Selected image ID
onSelect | `function` | `undefined` | Y | Retrieve input value to be saved as object with different values
onRemove | `function` | `undefined` | Y | Retrieve removing action
onOpen | `function` | `undefined` | Y | Retrieve an action on opening the modal for uploading an image
onClose | `function` | `undefined` | Y | Retrieve and action on closing the modal for uploading an image