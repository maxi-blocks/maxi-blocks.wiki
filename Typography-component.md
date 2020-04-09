# Typography
Include a popover with font style options on Inspector Control for the Block. 
This component creates its own `<style>` element on the HTML skeleton, so its styles doesn't need to be attached on the block.

## Files path
`'/src/components/typography/'`

## Usage
Renders font options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { typographyAttributes } from '../components/typography/index';

#Component
import Typography from '../components/typography/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...typographyAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <Typography
                    fontOptions={props.attributes.fontOptions}
                    onChange={value => setAttributes({props.attributes.fontOptions: value})}
                    target="some-element"
                    className="some-class"
                    classNamePopover="some-class"
                    buttonText="Some Text"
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
```jsx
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
        "color": "#9b9b9b"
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
        "font-size": 26,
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
```

All properties are necessary on the object.

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`fontOptions` | `string` | `none` | Y | Stringified object that contains all the information for the attribute
`onChange` | `function` | `none` | Y | Function that returns the new stringified input value
`target` | `string` | `''` | N | Class name of the object inside the block that component options should affect
`className` | `string` | `gx-popover-control` | N | Label and button wrapper class name
`classNamePopover` | `string` | `'gx-popover gx-fontpopover'` | N | Popover class name
`buttonText` | `string` | `'Typography'` | N | Button text (hidden)

# Block properties or subelement block properties
In case of wanting to use the component once or for the general block, use the default attributes showed on the example. For more than one use on the same block or for subelements, use a new attribute cloning the original one (important to change the `label` field).