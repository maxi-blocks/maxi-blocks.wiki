# Typography Control
Include a popover with font style options on Inspector Control for the Block. 

## Files path
`'/src/components/typography-control/'`

## Usage
Renders font options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import TypographyControl from '../components/typography-control';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        fontOptions: {
            type: 'string',
            default: JSON.stringify(/* See main prop: fontOptions */)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <Typography
                    fontOptions={props.attributes.fontOptions}
                    onChange={value => setAttributes({props.attributes.fontOptions: value})}
                    target="some-element"
                    className="some-class"
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: fontOptions
Value should content a class with next structure:
````
{
    "label": "Typography",
    "font": "Roboto",
    "options": {
        "100": "http://fonts.gstatic.com/s/roboto/v20/KFOkCnqEu92Fr1MmgWxPKTM1K9nz.ttf",
        "100italic": "http://fonts.gstatic.com/s/roboto/v20/KFOiCnqEu92Fr1Mu51QrIzcXLsnzjYk.ttf",
        "300": "http://fonts.gstatic.com/s/roboto/v20/KFOlCnqEu92Fr1MmSU5vAx05IsDqlA.ttf",
        "300italic": "http://fonts.gstatic.com/s/roboto/v20/KFOjCnqEu92Fr1Mu51TjARc9AMX6lJBP.ttf",
        "400": "http://fonts.gstatic.com/s/roboto/v20/KFOmCnqEu92Fr1Me5WZLCzYlKw.ttf",
        "italic": "http://fonts.gstatic.com/s/roboto/v20/KFOkCnqEu92Fr1Mu52xPKTM1K9nz.ttf",
        "500": "http://fonts.gstatic.com/s/roboto/v20/KFOlCnqEu92Fr1MmEU9vAx05IsDqlA.ttf",
        "500italic": "http://fonts.gstatic.com/s/roboto/v20/KFOjCnqEu92Fr1Mu51S7ABc9AMX6lJBP.ttf",
        "700": "http://fonts.gstatic.com/s/roboto/v20/KFOlCnqEu92Fr1MmWUlvAx05IsDqlA.ttf",
        "700italic": "http://fonts.gstatic.com/s/roboto/v20/KFOjCnqEu92Fr1Mu51TzBhc9AMX6lJBP.ttf",
        "900": "http://fonts.gstatic.com/s/roboto/v20/KFOlCnqEu92Fr1MmYUtvAx05IsDqlA.ttf",
        "900italic": "http://fonts.gstatic.com/s/roboto/v20/KFOjCnqEu92Fr1Mu51TLBBc9AMX6lJBP.ttf"
    },
    "general": {
        "color": "#9b9b9b",
        "text-shadow": "none",
        "text-align": "left"
    },
    "desktop": {
        "font-sizeUnit": "px",
        "font-size": 16,
        "line-heightUnit": "px",
        "line-height": 26,
        "letter-spacingUnit": "px",
        "letter-spacing": 0,
        "font-weight": 400,
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none"
    },
    "tablet": {
        "font-sizeUnit": "px",
        "font-size": 16,
        "line-heightUnit": "px",
        "line-height": 26,
        "letter-spacingUnit": "px",
        "letter-spacing": 0,
        "font-weight": 400,
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none"
    },
    "mobile": {
        "font-sizeUnit": "px",
        "font-size": 16,
        "line-heightUnit": "px",
        "line-height": 26,
        "letter-spacingUnit": "px",
        "letter-spacing": 0,
        "font-weight": 400,
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none"
    }
}
````

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`fontOptions` | `string` | `none` | Y | Stringified object that contains all the information for the attribute
`defaultColor` | `string` | `'#9b9b9b'` | Default color in case font color is reset
`onChange` | `function` | `none` | Y | Function that returns the new stringified input value
`className` | `string` | `gx-popover-control` | N | Label and button wrapper class name
`target` | `string` | `''` | N | Class name of the object inside the block that component options should affect

## Some considerations
1. This component retrieve automatically its style on a <style> element.