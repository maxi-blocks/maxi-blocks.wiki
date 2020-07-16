Include a set of options for typography on Inspector Control for the Block. 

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

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        fontOptions: {
            type: 'string',
            default: JSON.stringify(mainObject)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <Typography
                    fontOptions={props.attributes.fontOptions}
                    onChange={value => setAttributes({props.attributes.fontOptions: value})}
                    className="some-class"
                    breakpoint={props.deviceType}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main Object
Value should content a class with next structure:
````
{
    "label": "Typography",
    "general": {
        "font-family": "Roboto",
        "font-options": {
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
        "color": "#9b9b9b",
        "text-align": "left",
        "font-sizeUnit": "px",
        "font-size": 16,
        "line-heightUnit": "px",
        "line-height": 26,
        "letter-spacingUnit": "px",
        "letter-spacing": 0,
        "font-weight": 400,
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": ""
    },
    "xl": {
        "font-family": "",
        "font-options": {},
        "color": "",
        "text-align": "",
        "font-sizeUnit": "px",
        "font-size": "",
        "line-heightUnit": "px",
        "line-height": "",
        "letter-spacingUnit": "px",
        "letter-spacing": "",
        "font-weight": "",
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": "none"
    },
    "l": {
        "font-family": "",
        "font-options": {},
        "color": "",
        "text-align": "",
        "font-sizeUnit": "px",
        "font-size": "",
        "line-heightUnit": "px",
        "line-height": "",
        "letter-spacingUnit": "px",
        "letter-spacing": "",
        "font-weight": "",
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": "none"
    },
    "m": {
        "font-family": "",
        "font-options": {},
        "color": "",
        "text-align": "",
        "font-sizeUnit": "px",
        "font-size": "",
        "line-heightUnit": "px",
        "line-height": "",
        "letter-spacingUnit": "px",
        "letter-spacing": "",
        "font-weight": "",
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": "none"
    },
    "s": {
        "font-family": "",
        "font-options": {},
        "color": "",
        "text-align": "",
        "font-sizeUnit": "px",
        "font-size": "",
        "line-heightUnit": "px",
        "line-height": "",
        "letter-spacingUnit": "px",
        "letter-spacing": "",
        "font-weight": "",
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": "none"
    },
    "xs": {
        "font-family": "",
        "font-options": {},
        "color": "",
        "text-align": "",
        "font-sizeUnit": "px",
        "font-size": "",
        "line-heightUnit": "px",
        "line-height": "",
        "letter-spacingUnit": "px",
        "letter-spacing": "",
        "font-weight": "",
        "text-transform": "none",
        "font-style": "normal",
        "text-decoration": "none",
        "text-shadow": "none"
    }
}
````

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
fontOptions | `string` | `none` | Y | Stringified object that contains all the information for the attribute
defaultColor | `string` | `'#9b9b9b'` | Default color in case font color is reset
onChange | `function` | `none` | Y | Function that returns the new stringified input value
className | `string` | `gx-popover-control` | N | Label and button wrapper class name
hideAlignment | `boolean` | `false` | N | Toggles between show/hide aligment options
breakpoint | `string` | `none` | Y | [Responsive stage](https://github.com/yeahcan/maxi-blocks/wiki/Responsive-and-breakpoints#devicetype)