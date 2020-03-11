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
For a new responsive CSS property, first should be registered as a new meta on {Source 1}. Secondly, the block/component should retrieve and save the meta with the next structure stringified object:
```jsx
{
  "label": "example",
  "desktop": {
    "valueTop": 0,
    "valueRight": 0,
    "valueBottom": 0,
    "valueLeft": 0,
  },
  "tablet": {
    "valueTop": 0,
    "valueRight": 0,
    "valueBottom": 0,
    "valueLeft": 0,
  },
  "mobile": {
    "valueTop": 0,
    "valueRight": 0,
    "valueBottom": 0,
    "valueLeft": 0,
  }
}
```
All properties are necessary on the object. Properties beginning with 'value' inside `desktop`, `tablet` and `mobile` will be displayed as CSS, so they should have the proper CSS name. Ex: 'valueTop' on padding execution would be 'padding-top'.
This object will be used, as the uniqueID and the old value of the meta, as this example:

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

saveAndSend();
```

# Examples and reference
Recommend checking the sources and `Dimension Control` component source