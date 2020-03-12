# Size Control
Include options for block width and height on Inspector Control for the Block.

## Files path
`'/src/components/size-control'`

## Usage
Renders a selector with image position options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { sizeControlAttributes } from '../components/size-control/index';
#Component
import { SizeControl } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...sizeControlAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <SizeControl 
                    {...props}
                    maxWidthUnit={props.attributes.maxWidthUnit}
                    maxWidth={props.attributes.maxWidth}
                    widthUnit={props.attributes.widthUnit}
                    blockWidth={props.attributes.blockWidth}
                    minWidthUnit={props.attributes.minWidthUnit}
                    minWidth={props.attributes.minWidth}
                    maxHeightUnit={props.attributes.maxHeightUnit}
                    maxHeight={props.attributes.maxHeight}
                    heightUnit={props.attributes.heightUnit}
                    blockHeight={props.attributes.blockHeight}
                    minHeightUnit={props.attributes.minHeightUnit}
                    minHeight={props.attributes.minHeight}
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
Name | Type | Default | Description
--- | --- | --- | ---
`maxWidthUnit` | `string`| `px` | Defines the unit to use on max-width
`maxWidth` | `number`| `''` | Defines the max-width size
`WidthUnit` | `string`| `px` | Defines the unit to use on width
`Width` | `number`| `''` | Defines the width size
`minWidthUnit` | `string`| `px` | Defines the unit to use on min-width
`minWidth` | `number`| `''` | Defines the min-width size
`maxHeightUnit` | `string`| `px` | Defines the unit to use on max-height
`maxHeight` | `number`| `''` | Defines the max-height size
`HeightUnit` | `string`| `px` | Defines the unit to use on height
`Height` | `number`| `''` | Defines the height size
`minHeightUnit` | `string`| `px` | Defines the unit to use on min-height
`minHeight` | `number`| `''` | Defines the min-height size

# Block properties or subelement block properties
This block has default attributes ready for being used on case of being necessary in the general block or just once in the block. The way it would look on code would be:

```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { sizeControlAttributes } from '../components/size-control/index';
#Component
import { SizeControl } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        ...sizoControlAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <SizeControl 
                    {...props}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```
In this case the block will use the default attributes loaded from the attributes source. 
If instead of this general block component is needed and wandering to use the component to reach on the scope another subelement on the block, block has to content specific attributes for this subelement as the component need to be fulfilled with borderRadiusTarget and borderWidthTarget properties. It should look like this:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { sizeControlAttributes } from '../components/size-control/index';
#Component
import { SizeControl } from '../components/size-control/index';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        maxWidthUniExamplet: {
            type: 'string',
            default: 'px',
        },
        maxWidthExample: {
            type: 'number',
        },
        widthUnitExample: {
            type: 'string',
            default: '%',
        },
        blockWidthExample: {
            type: 'number',
        },
        minWidthUnitExample: {
            type: 'string',
            default: 'px',
        },
        minWidthExample: {
            type: 'number',
        },
        maxHeightUnitExample: {
            type: 'string',
            default: 'px',
        },
        maxHeightExample: {
            type: 'number',
        },
        heightUnitExample: {
            type: 'string',
            default: '%',
        },
        blockHeightExample: {
            type: 'number',
        },
        minHeightUnitExample: {
            type: 'string',
            default: 'px',
        },
        minHeightExample: {
            type: 'number',
        },
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <SizeControl 
                    maxWidthUnit={props.attributes.maxWidthUnitExample}
                    maxWidth={props.attributes.maxWidthExample}
                    widthUnit={props.attributes.widthUnitExample}
                    blockWidth={props.attributes.blockWidthExample}
                    minWidthUnit={props.attributes.minWidthUnitExample}
                    minWidth={props.attributes.minWidthExample}
                    maxHeightUnit={props.attributes.maxHeightUnitExample}
                    maxHeight={props.attributes.maxHeightExample}
                    heightUnit={props.attributes.heightUnitExample}
                    blockHeight={props.attributes.blockHeightExample}
                    minHeightUnit={props.attributes.minHeightUnitExample}
                    minHeight={props.attributes.minHeightExample}
                    setAttributes={props.setAttributes}
                />
            </InspectorControls>
        )
    }
    save: () => {
        return null;
    }
} );
```

## Some considerations
1. {...props} doesn't need to be added, although it's a good idea on general block settings. In case of being reaching a subelement, 'setAttributes' should be retrieved by the block, so can be send as a component prop (recommended) or including {...props}.