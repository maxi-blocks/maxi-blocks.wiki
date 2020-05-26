**_This document may show old and non updated information_**

# General
The way Gutenberg Extra retrieves the responsive style in both backend and frontend can be described in a simple definition: saves an object on a specific metafield of the post with the information, and then is retrieved by PHP as a `<style>` on the HTML.

## Sources
1. Register meta:
`...src/includes/classes/class-post-meta.php`
2. Create block attribute:
`...src/extensions/attributes/index.js`
3. Retrieve and print `<style>` component:
`...src/includes/classes/class-responsive-frontend-block-styles.php`
4. Modify `<style>` component on Editor:
`...js/gutenberg_scripts.js` => {ResponsiveStylesResolver && BackEndResponsiveStyles}

## Block specifications:
Allowed blocks on {Source 2} will content a specific and uniqueID as an attribute => props.attributes.uniqueID
It should be use on `edit` and `save` parts of the block, and inserted as className:
```jsx
edit.js =>
    let classes = classnames( className );
    if ( className.indexOf(uniqueID) === -1 ) {
        classes = classnames( classes, uniqueID )
    }
save.js =>
    let classes = classnames( className );
    if ( uniqueID && (typeof uniqueID !== 'undefined') ) {
        classes = classnames( classes, uniqueID )
    }
````

## Adding responsive style to a block
For allowing a new block to content a `uniqueID` attribute is necessary to add it on {Source 2}.

## Adding a new responsive CSS property on a block/component
The block/component should retrieve and save the meta with the next structure stringified object:
```jsx
{
    "label": "example",
    "general": {
        "someValue": "",
    },
    "desktop": {
        "someValue": "",
    },
      "tablet": {
        "someValue": "",
    },
    "mobile": {
        "someValue": "",
    }
}
```
The objects inside with names `general`, `desktop`, `tablet` and `mobile` will display the styles on each device. General will be add to desktop.
In general, properties beginning with 'someValue' will be displayed as CSS, so they should have the proper CSS name. Ex: 'valueTop' on padding execution would be 'padding-top'. 
If the element has different units for different values, should have the same name with 'Unit' at the end, and should be first on the object:
```jsx
{
    'widthUnit': 'px',
    'width': 0
}
```
Find an example on: [ButtonStyles](https://github.com/yeahcan/gutenberg-extra/wiki/Button-Styles-Component#main-prop-buttonsettings)
If the element has just one unit for all the values, should have a key with the value on the first depth:
```jsx
{
    "label": "example",
    "unit": "px",
    "general": {
        "someValue": "",
    },
    "desktop": {
        "someValue": "",
    },
      "tablet": {
        "someValue": "",
    },
    "mobile": {
        "someValue": "",
    }
}
```
Find an example on: [Dimension Control](https://github.com/yeahcan/gutenberg-extra/wiki/Dimensions-Control-Component#main-prop-value)

Sometimes the object can be create artificially. Find an example on: [ButtonStyles](https://github.com/yeahcan/gutenberg-extra/blob/42ebb6a31569b70d799e40ab9af0118613f6b57b/src/components/button-styles/index.js#L103)

This object will be used by `ResponsiveStylesResolver`, as `uniqueID` (and some times target prop) and old meta, to retrieve an update meta and be sended to save to the registred post-meta {source 1}.
This is an example:
```jsx
{...}
/**
* Retrieves the old meta data
*/
const getMeta = () => {
	let meta = select('core/editor').getEditedPostAttribute('meta')._gutenberg_extra_responsive_styles;
	return meta ? JSON.parse(meta) : {};
}

/**
* Creates a new object that 
*
* @param {string} target	Block attribute: uniqueID
* @param {obj} meta		Old and saved metadate
* @param {obj} this.values	New values to add
*/
const metaValue = () => {
	const meta = getMeta();
	const target = select( 'core/block-editor' ).getBlockAttributes(select( 'core/block-editor' ).getSelectedBlockClientId()).uniqueID;
	const responsiveStyle = new ResponsiveStylesResolver( target, meta, this.values );
	const response = JSON.stringify(responsiveStyle.getNewValue);
	return response;
}

/**
* Saves and send the data. Also refresh the styles on Editor
*/
const saveAndSend = () => {
	onChange( JSON.stringify(this.values) );
	dispatch('core/editor').editPost({
		meta: {
			_gutenberg_extra_responsive_styles: metaValue(),
		},
	});
	new BackEndResponsiveStyles(getMeta());
}
```

# Examples and reference
Find some examples and references on next components:
1. [BackgroundControl](https://github.com/yeahcan/gutenberg-extra/wiki/Background-Control-Component)
2. [BoxShadow](https://github.com/yeahcan/gutenberg-extra/wiki/Box-Shadow-Component)
3. [ButtonStyle](https://github.com/yeahcan/gutenberg-extra/wiki/Button-Styles-Component)
4. [ImageSettings](https://github.com/yeahcan/gutenberg-extra/wiki/Image-Settings-Component)
5. [Typography](https://github.com/yeahcan/gutenberg-extra/wiki/Typography-component)