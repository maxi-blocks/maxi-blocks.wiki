Include a videoplayer on blocks.

## Files path
`'/src/components/video-control'`

## Usage
Renders axis control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import AxisControl from '../components/axis-control/';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        VideoPlayerExample: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            </ResizableBox>
                <VideoPlayer videoOptions={props.attributes.VideoPlayerExample} />
            </ResizableBox>
        )
    }
    save: () => {
        return null;
    }
} );
```

#Main prop: videoPlayerOptions

```jsx
{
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
    }
}
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
videoOptions | `string` | `none` | Y | Stringified object with values