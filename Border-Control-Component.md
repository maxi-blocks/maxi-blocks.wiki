# Border Control
Include border options on Inspector Control for the Block.

## Files path
`'/src/components/border-control'`

## Usage
Renders border options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { BlockBorder } from '../components/block-border/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        border: {
            type: 'string',
            'default': JSON.stringify(/*Refer main prop: borderOptions*/)
        }
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BlockBorder 
                    backgroundOptions,
                    className,
                    onChange
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: borderOptions
```jsx
{
    "label": "Border",
    "defaultBorderColor": "#ffffff",
    "general": {
        "border-color": "#ffffff",
        "border-style": "solid"
    },
    "borderWidth": {
        "label": "Border width",
        "unit": "px",
        "max": 1000,
        "desktop": {
            "border-top-width": 0,
            "border-right-width": 0,
            "border-bottom-width": 0,
            "border-left-width": 0,
            "sync": true
        },
        "tablet": {
            "border-top-width": 0,
            "border-right-width": 0,
            "border-bottom-width": 0,
            "border-left-width": 0,
            "sync": true
        },
        "mobile": {
            "border-top-width": 0,
            "border-right-width": 0,
            "border-bottom-width": 0,
            "border-left-width": 0,
            "sync": true
        }
    },
    "borderRadius": {
        "label": "Border radius",
        "unit": "px",
        "max": 1000,
        "desktop": {
            "border-top-left-radius": 0,
            "border-top-right-radius": 0,
            "border-bottom-right-radius": 0,
            "border-bottom-left-radius": 0,
            "sync": true
        },
        "tablet": {
            "border-top-left-radius": 0,
            "border-top-right-radius": 0,
            "border-bottom-right-radius": 0,
            "border-bottom-left-radius": 0,
            "sync": true
        },
        "mobile": {
            "border-top-left-radius": 0,
            "border-top-right-radius": 0,
            "border-bottom-right-radius": 0,
            "border-bottom-left-radius": 0,
            "sync": true
        }
    }
}
````

## Props

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`borderOptionsp` | `string` | `none` | Y | Stringified object with values
`className` | `string` | `gx-border-control` | N | Classes for the component
`onChange` | `function` | `none` | Y | Retrieve element to save
`target` | `string` | `none` | N | If default, it will affect current block

## Some considerations
1. This component retrieve automatically its style on a <style> element.