Include divider options on Inspector Control for the Block.

## Files path
`/src/components/divider-control`

## Usage
Renders DividerControl on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import ColorControl from '../components/divider-control/';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'maxi-blocks',
    attributes: {
        dividerOptions: {
            type: 'string',
            default: JSON.stringify(mainObject)
        },
        lineOrientation: {
            type: 'string',
            default: 'horizontal'
        },
    },
    edit: (props) => {
        return (
            <InspectorControls>
                <DividerControl
                    dividerOptions={props.attributes.dividerOptions}
                    lineOrientation={props.attributes.lineOrientation}
                    onChange={value => props.setAttributes({dividerOptions: value})}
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
dividerOptions | `string` | `none` | Y | Component value with divider options
lineOrientation | `string` | `none` | Y | Chose between horizontal or vertial line
onChange | `function` | `none` | Y | Retrieve element to save
disableColor/disableLineStyle/disableBorderRadius | `boolean` | `false` | Toggle between show/hide color, line-style and border-radius options