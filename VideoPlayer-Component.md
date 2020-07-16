Include a videoplayer on blocks.

## Files path
`'/src/components/video-control'`

## Usage
Renders axis control on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { ResizableBox } = wp.components;
const { registerBlockType } = wp.blocks;

#Component
import VideoPlayer from '../components/video-player/';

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

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
videoOptions | `string` | `none` | Y | Stringified object with values