# Link Options Control
Include link options on Inspector Control and link element for the Block.

## Files path
`'/src/components/link-options-control'`

## Usage
Renders different options for linking on Inspector Control:
```jsx
const { __ } = wp.i18n;
const { InspectorControls } = wp.blockEditor;
const { registerBlockType } = wp.blocks;

#Component
import { 
    LinkOptions 
    Link
} from '../components/link-options-control';

registerBlockType( 'gutenberg-extra/example-block', {
    title: __('Example block', 'gutenberg-extra'),
    icon: icon,
    category: 'gutenberg-extra-blocks',
    supports: { 
        align: true,
    },
    attributes: {
        linkIptions: {
            type: 'string',
            default: JSON.stringify(/* See main prop: linkOptions */)
        },
        linkTitle: {
            type: 'string',
        },
    },
    edit: (props) => {
        return [
                <InspectorControls>
                    <LinkOptions
                        label={__("Some title", 'gutenberg-extra')}
                        link={props.attributes.link}
                        onChangeLink={value => props.setAttributes({ props.attributes.link: value })}
                        linkOptions={props.attributes.linkOptions}
                        onChangeOptions={value => { props.setAttributes({ props.attributes.linkOptions: value }); }}
                    />
                </InspectorControls>,
                <Link
                    link={props.attributes.link}
                    linkOptions={props.attributes.linkOptions}
                    className="some-class"
                >
                    <SomeBlocks/>
                <Link />
        ]
    }
    save: () => {
        return null;
    }
} );
```

## Main prop: linkOptions
````
{
    "opensInNewWindow": false,
    "addNofollow": false,
    "addNoopener": false,
    "addNoreferrer": false,
    "addSponsored": false,
    "addUgc": false
}
````

## Props
For `<LinkOptions>`:
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`label` | `string` | `none` | Y | Defines the label to show on the element
`link` | `string` | `''` | Y | Defines the URL to use on the element
`onChangeLink` | `function` | `none` | Y | A function that receives the value of the link input
`linkOptions` | `string` | `'{"opensInNewWindow":false,"addNofollow":false,"addNoopener":false,"addNoreferrer":false,"addSponsored":false,"addUgc":false}'` | Y | Stringified object as a string that return all the options for the link such as: `openinnewwindow`, `nofollow`, `noreferrer`, `sponsored` and udg`.
`onChangeOptions` | `function` | `none` | Y | A function that receives stringified object value of the different link options

For `<Link>`:
Name | Type | Default | Required | Description
--- | --- | --- | --- | ---
`link` | `string` | `''` | Y | Defines the URL to use on the element
`linkOptions` | `string` | `'{"opensInNewWindow":false,"addNofollow":false,"addNoopener":false,"addNoreferrer":false,"addSponsored":false,"addUgc":false}'` | Y | Stringified object as a string that return all the options for the link such as: `openinnewwindow`, `nofollow`, `noreferrer`, `sponsored` and udg`.
`<Link>` component accepts extra properties; just add the name of the property and the value. I.e.: className="some-class".
