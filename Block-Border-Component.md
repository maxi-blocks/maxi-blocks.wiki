# Block border
Include border options on Inspector Control for the Block.

## Files path
`'/src/components/block-border'`

## Usage
Renders border options on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { blockBorderAttributes } from '../components/block-border/index';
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
        ...blockBorderAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BlockBorder 
                    {...props}
                    colorTitle = {__('Some title', 'gutenberg-extra')}
                    borderColor = {props.attributes.borderColor}
                    colorLabel = {__('Some label', 'gutenberg-extra')}
                    borderTypeLabel = {__("Some label", 'gutenberg-extra')}
                    borderTypeClassName = "some-class"
                    borderType = {props.attributes.borderType}
                    borderTypeOptions = {[
                        { label: 'Option 1', value: 'option1' },
                        { label: 'Option 2', value: 'option2' },
                    ]}
                    borderRadius = {props.attributes.borderRadius}
                    borderWidth = {props.attributes.borderWidth}
                    borderRadiusTarget = 'some-subelement-class'
                    borderWidthTarget = 'some-subelement-class'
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

Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`colorTitle` | `string` | `'Color Settings'` | N | Color input title
`borderColor` | `string`| `''` | Y | Returns an hex of the color border
`onChangeBorderColor` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`colorLabel` | `string` | `Border Colour` | N | Color input label
`borderTypeLabel` | `string` | `Border Type` | N | Border type input label
`borderTypeClassName` | `string` | `gx-border-type` | N | Border type selector class name
`borderType` | `string` | `none` | Y | Block property with saved value
`onChangeBorderType` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`borderTypeOptions` | `array` | `[{ label: 'None', value: 'none' },{ label: 'Dotted', value: 'dotted' },{ label: 'Dashed', value: 'dashed' },{ label: 'Solid', value: 'solid' },{ label: 'Double', value: 'double' },{ label: 'Groove', value: 'groove' },{ label: 'Ridge', value: 'ridge' },{ label: 'Inset', value: 'inset' },{ label: 'Outset', value: 'outset' },]` | N | Selector that in default returns one of the next options: `None`,`Dotted`,`Dashed`,`Solid`,`Double`,`Groove`,`Ridge`,`Inset`,`Outset`.
`borderRadius` | `string` | `'{"label":"Border radius","unit":"px","max":"1000","desktop":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"tablet":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"mobile":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true}}'` | Y | Stringified object that contains all the information for the attribute
`onChangeBorderRadius` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`borderWidth` | `string` | `'{"label":"Border width","unit":"px","max":"1000","desktop":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"tablet":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"mobile":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true}}'` | Y | Stringified object that contains all the information for the attribute
`onChangeBorderWidth` | `function` | `undefined` | N(*) | Retrieve input value to be saved
`borderRadiusTarget` | `string` | `''` | N | In case to reach with border-radius property on the scope a subelement of the block
`borderWidthTarget` | `string` | `''` | N | In case to reach with border-width property on the scope a subelement of the block

(*) if ALL these functions are established as props, 'props.setAttributes' is not necessary. In case that one of these props is not set, 'props.setAttributes' is necessary.

# Block properties or subelement block properties
This block has default attributes ready for being used on case of being used in the general block. The way it would look on code would be:

```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Attributes
import { blockBorderAttributes } from '../components/block-border/index';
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
        ...blockBorderAttributes
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BlockBorder 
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
import { blockBorderAttributes } from '../components/block-border/index';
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
        borderColorExample: {
            type: 'string',
                default: "",
            },
        borderTypeExample: {
            type: 'string',
            default: 'none',
        },
        borderRadiusExample: {
            type: 'string',
            default: '{"label":"Border radius","unit":"px","max":"1000","desktop":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"tablet":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true},"mobile":{"border-top-left-radius":0,"border-top-right-radius":0,"border-bottom-right-radius":0,"border-bottom-left-radius":0,"sync":true}}'
		},
        borderWidthExample: {
            type: 'string',
            default: '{"label":"Border width","unit":"px","max":"1000","desktop":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"tablet":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true},"mobile":{"border-top-width":0,"border-right-width":0,"border-bottom-width":0,"border-left-width":0,"sync":true}}'
		}
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <BlockBorder 
                    borderColor={props.attributes.borderColorExample}
                    borderType={props.attributes.borderTypeExample}
                    borderRadius={props.attributes.borderRadiusExample}
                    borderWidth={props.attributes.borderWidthExample}
                    borderRadiusTarget="subelement-class"
                    borderWidthTarget="subelement-class"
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
2. Both properties 'borderRadiusTarget' and 'borderWidthTarget' should contain a class of the element nested on the block without a `.` in front. The scope of the result `<style>` element will be: `.parent-block .subelement`.