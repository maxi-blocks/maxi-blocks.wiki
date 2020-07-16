Include a shape divider on the top and bottom of the blocks.

## Files path
`'/src/components/shape-divider'`

## Usage
Renders shape divider options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { __experimentalBlock } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ShapeDividerControl from '../components/shape-divider-control';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        shapeDividerExample: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            <__experimentalBlock>
                <ShapeDivider
                    shapeDividerOptions={prop.attributes.shapeDividerExample}
                />
                ...
                <ShapeDivider
                    position='bottom'
                    shapeDividerOptions={prop.attributes.shapeDividerExample}
                />
            </__experimentalBlock>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main object
````
{
    "label": "Shape Divider",
    "top": {
        "height": "100",
        "heightUnit": "px",
        "opacity": 1,
        "shapeStyle": "",
        "colorOptions": {
            "color": "#000000",
            "defultColor": "#000000",
            "gradient": "",
            "defaultGradient": "",
            "gradientAboveBackground": false
        }
    },
    "bottom": {
        "height": "100",
        "heightUnit": "px",
        "opacity": 1,
        "shapeStyle": "",
        "colorOptions": {
            "color": "#000000",
            "defultColor": "#000000",
            "gradient": "",
            "defaultGradient": "",
            "gradientAboveBackground": false
        }
    }
}
````

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
shapeDividerOptions | `string` | `none` | Y | Stringified object with values
position | `string` | `top` | Y | Direction of shape divider