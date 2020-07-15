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

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        backgroundControlExample: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BackgroundControl
                    backgroundOptions={props.attributes.backgroundControlExample}
                    onChange={value => props.setAttributes({ props.attributes.backgroundControlExample: value })}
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
        "sizeSettings": {
          "size": "cover",
          "widthUnit": "%",
          "width": 100,
          "heightUnit": "%",
          "height": 100
        },
        "repeat": "no-repeat",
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
    "videoOptions": {
      "mediaID": "",
      "mediaURL": "",
      "width": "100",
      "widthUnit": "%",
      "height": "100",
      "heightUnit": "%",
      "fill": "cover",
      "position": "unset",
      "autoplay": 0,
      "loop": 0,
      "muted": 0,
      "controls": 0,
      "preload": "metadata"
    },
    "colorOptions": {
      "color": "",
      "defultColor": "",
      "gradient": "",
      "defaultGradient": "",
      "gradientAboveBackground": false
    }
  }

```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
className | `string` | `maxi-background-control'` | N | Retrieve a class for the component
backgroundOptions | `string` | `none` | Y | Block property with stringified object saved value
onChange | `function` | `undefined` | Y | Retrieve input value to be saved
disableImage/disableVideo | `boolean` | `false` | N | Toggle image/video options

## Some considerations
1. This component uses a [handler](https://github.com/yeahcan/maxi-blocks/wiki/Styling-API#13-handlers) called 'getBackgroundObject' for Styling API