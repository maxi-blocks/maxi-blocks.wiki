# Divider Components
Include __divder settings__ on Inspector Control and __divider__ for editor and frontend.

## Files path
`'/src/components/divider-settings'`

## Usage
Renders a selector with headers options on Inspector Control:
```jsx
const { registerBlockType } = wp.blocks;

#Component
import { 
    DividerSettings,
    Divider
} from '../components/divider-settings';

registerBlockType( 'gutenberg-extra/example-block', {
	title: __('Example block', 'gutenberg-extra'),
	icon: icon,
	category: 'gutenberg-extra-blocks',
	supports: { 
        align: true,
    },
    attributes: {
        divider: {
            type: 'string',
            default: JSON.stringify(/* Refer main prop: dividerSettings */)
        }
    },
    edit: (props) => {
        return [
            <Divider 
                dividerSettings={props.attributes.divider}
                onChange={value => props.setAttributes({ props.attributes.divider: value })}
                target='.some-class'
            />,
            <Divider 
                dividerSettings={props.attributes.divider}
            />
        ]
    }
    save: () => {
        return (
            <Divider 
                dividerSettings={props.attributes.divider}
            />
        )
    }
} );
```

## Props
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`dividerSettings` | `string` | `none` | Y | Stringified object with values
`onChange` | `function` | `none` | Y | Returns new value
`target` | `string` | `none` | N | Class name of the object inside the block that component options should affect

## Some considerations
1. This component retrieve automatically its style on a <style> element.