# Background Control 
Include background options on Inspector Control for the Block.

## Files path
`'/src/components/background-control'`

## Usage
Renders popover control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import BackgroundControl from '../components/background-control/';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        backgroundControlExample: {
            type: 'string',
            default: '{"label":"Background","backgroundOptions":[{"imageOptions":{"mediaID":"","mediaURL":""},"sizeOptions":{"size":"auto","widthUnit":"%","width":100,"heightUnit":"%","height":100},"repeat":"repeat","positionOptions":{"position":"center center","widthUnit":"%","width":0,"heightUnit":"%","height":0},"origin":"padding-box","clip":"border-box","attachment":"scroll"}],"colorOptions":{"color":"","gradient":"","gradientAboveBackground":false},"blendMode":"normal"}'
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BackgroundControl
                    label={__('Some label', 'gutenberg-extra')}
                    className="some-class"
                    backgroundOptions={props.attributes.backgroundControlExample}
                    onChange={value => props.setAttributes({ props.attributes.backgroundControlExample: value })}
                    target="some-target"
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: backgroundOptions
Value should content a class with next structure:
```jsx
{
    "label": "Background",
    "backgroundOptions": [
        {
            "imageOptions": {
                "mediaID": "",
                "mediaURL": ""
            },
            "sizeOptions": {
                "size": "auto",
                "widthUnit": "%",
                "width": 100,
                "heightUnit": "%",
                "height": 100
            },
            "repeat": "repeat",
            "positionOptions": {
                "position": "center center",
                "widthUnit": "%",
                "width": 0,
                "heightUnit": "%",
                "height": 0
            },
            "origin": "padding-box",
            "clip": "border-box",
            "attachment": "scroll"
        }
    ],
    "colorOptions": {
        "color": "",
        "gradient": "",
        "gradientAboveBackground": false
    },
    "blendMode": "normal"
}
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
label | `string` | `Background` | N | Retrieve a label for the component
className | `string` | `gx-background-control` | N | Retrieve a class for the component
backgroundOptions | `string` | `none` | Y | Block property with stringified object saved value
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
target | `string` | `none` | N | If default, it will affect current block

## Some considerations
1. This component retrieve automatically its style on a <style> element.