# CheckBox Control
Include custom checkbox on Inspector Control for the Block.

## Files path
`'/src/components/checkbox-control'`

## Usage
Renders different options for linking on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import CheckBoxControl from '../components/checkbox-control';

registerBlockType( 'maxi-blocks/example-block', {
    title: __('Example block', 'maxi-blocks'),
    icon: icon,
    category: 'mxi-blocks',
    attributes: {
        someAttribute: {
            type: 'boolean',
            default: true
        }
    },
    edit: (props) => {
        return [
                <InspectorControls>
                    <CheckBoxControl
                        label={__('Some label', 'gutenberg-extra')}
                        id='some-id'
                        checked={props.attributes.someAttribute}
                        onChange={value => setAttribute({props.attributes.someAttribute: value})}
                    />
                </InspectorControls>,
        ]
    }
    save: () => {
        return null;
    }
} );
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`id` | `string` | `''` | N | Defines the id to show on the element
`title` | `string` | `''` | N | Defines the title to show on the element
`help` | `string` | `''` | N | Defines the help to show on the element
`className` | `string` | `"maxi-checkbox-control"` | N | Defines the class to show on the element
`checked` | `boolean` | `none` | Y | Defines the state of the element
`label` | `string` | `none` | Y | Defines the label to show on the element
`value` | `string` | `''` | Y | Defines the URL to use on the element
`onChange` | `function` | `none` | Y | A function that receives the value of the link input