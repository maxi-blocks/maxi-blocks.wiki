## Types of migrators

While developing on Maxi we are going to experience at least 2 type of migrators necessities:

1. Attributes migrators
2. HTML migrators

Both are compatible, so sometimes they can come mixed.

## Understanding the errors of Gutenberg

### HTML saved errors

Gutenberg blocks are saved on WP DB as HTML code. Here’s an example:

```html
<!-- wp:maxi-blocks/group-maxi {"blockStyle":"light","isFirstOnHierarchy":true,"uniqueID":"group-maxi-2","customLabel":"Group_2"} -->

<div class="wp-block-maxi-blocks-group-maxi maxi-block maxi-group-block maxi-light group-maxi-2" id="group-maxi-2"></div>

<!-- /wp:maxi-blocks/group-maxi -->
```

This code can be divided into 2 parts:

1. The commented parts: save the block data, as the type of block and its attributes
2. The HTML part: contents the saved HTML data that is going to be displayed on frontend when a visitor required the post/page.

When the editor is loaded and has some saved content, Gutenberg parses these lines into blocks with the current structure it founds on the plugin (and that structure can be modified with the updates). If the new generated HTML doesn’t coincide with the saved one, we’re going to receive the famous blue error `Attempt block recovery`. That is what creators are going to find:

![blockerror](https://user-images.githubusercontent.com/50477222/178961234-7c017d91-0278-43ff-88f5-2b393b26ee53.jpg)


### Lost attributes

Other kind of errors on Gutenberg are related to the changes done in the attributes `type`. If we modify the `type` of some attributes, on the parsing from HTML code to block objects that attributes can be lost, and that can generate different problems, but basically in Maxi is the loose of styles. For example, if we have an attribute like:

```
test: {
    type: 'number'
}
```

and is saved on the attributes with a value like `"test":99;`` , if we do an update and modify the `type` to `string`, the value will be lost.

## Deprecation flow

To deal with these possible block updates on Gutenberg, their developers created the ‘[Block Deprecation](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/)’ updater. Most of the process for the deprecation migrations can be found in [`applyBlockDeprecatedVersions` function](https://github.com/WordPress/gutenberg/blob/trunk/packages/blocks/src/api/parser/apply-block-deprecated-versions.js). 

As commented in the documentation:

> Deprecations do not operate as a chain of updates in the way other software data updates, like database migrations, do. At first glance, it is easy to think that each deprecation is going to make the required changes to the data and then hand this new form of the block onto the next deprecation to make its changes
> 

So, basically what needs to happen is:

1. The block needs to be valid (so, can’t have an HTML saved error)
2. In case attribute updates are also necessary, `isEligible` has to be `true`.

And once found a deprecation object that covers that necessities, Gutenberg is going to apply it.

## Inconvenients

Considering the amount of settings, attributes and HTML code Maxi generates, updates can become a nightmare. Let’s consider the next situation based on [this e2e test](https://github.com/yeahcan/maxi-blocks/blob/130977cbf2c0e4ad48c9c2a0c1a356d051cf7ac8/src/extensions/styles/migrators/test/utils.js#L42-L111): Maxi has grown into 5 major versions (v0 to v4) updates that modify one block, sometimes the HTML and other times the attributes. Here’s the main component/block:

```jsx
const TestComponent = ({
	content = 'Testing',
	className = 'random',
	tagName: TagName = 'h1',
	...restProps
}) => (
	<TagName className={className} {...restProps}>
		{content}
	</TagName>
);
```

This component is fulfilled with its props and saved on Maxi v0. Then, in each version, we are going to modify something:

1. v1: we modify the content
2. v2: we add a new attribute to the HTML element
3. v3: add new class
4. v4: change the tagName

For a creator that saved on X version, the change to the last will need a different migrator. Consider we don't know that X version, so we need to plan for every of them. In this example the update is v4:

- From v0: needs all the possible migrators.
- From v1: need the last 3.
- From v2: need the last 2.
- From v3: need the last 1.

That means that, in this easy and simple example, we should create manually at least 4 migrators, from the most complex one to the simplest one. That’s an inconvenient, and mostly if we talk about 10 major releases (from v0 to v10) with much more than one block and one migrator per release. Is practically boundless and would consume much of our energy.

## Maxi BlockMigrator API

### Basic idea

The main objective of a BlockMigrator for Maxi is to simplify this combinations inconvenience Gutenberg produces. For it, we need to supply some way what Gutenberg doesn’t allow: lineal/secuencial updates for the blocks. So, the best way is, instead of producing the Deprecated objects Gutenberg claims for blocks updates, to create a method that automatically creates that objects. Said in other way: instead of creating manually all kind of possibilities for all the migrators combinations, create a methodology that combines the migrators automatically, returning as a result that Deprecated objects Gutenberg requires.

So, resuming, the basic idea of the BlockMigrator is to create the Deprecation objects Gutenberg needs for the blocks updates. Considering the example exposed on the last entrance with the 4 migrators created in each released major version, what BlockMigrator would return is:

```
// Each migrator is called `M${number}`
[
	M1 && M2 && M3 && M4, // From v0 to v4
	M1 && M2 && M3, // From v1 to v4
	M1 && M2 && M4, 
	M1 && M3 && M4,
	M2 && M3 && M4,
	M1 && M2, // From v2 to v4
	M1 && M3,
	M1 && M4,
	M2 && M3,
	M2 && M4,
	M3 && M4,
	M1, // From v3 to v4
	M2,
	M3,
	M4
]
```

The electability of the object Gutenberg is going to use for the update is under the commented conditionals:

1. HTML saved content has to coincide with the generated with the new migrator.
2. The function `isElegible` should return `true`, and in this case BlockMigrator forces to ensure that all the `isEligible` functions of each of the migrators is `true`.

So, with that we ensure a correct flow for each block and each version of Maxi.

### Implementation

To implement the BlockMigrator is necessary to add this snippet on the blockRegistry:

```js
deprecated: blockMigrator({
		attributes,
		save,
		prefix: 'button-',
		selectors: selectorsButton,
		migrators: [specificMigrator],
		isContainer: true,
	}),
```

### API

Each BlockMigrator migrator should be composed by:

```
{
	attributes (function) => returns an object of the deprecated attributes.
	isEligible (function) => returns true or false
	migrate (function) => returns the migrated attributes object
	save (function) => returns a React HTML modified element
}
```

Some ideas to consider while creating a migrator:

1. Each migrator should affect just one migration: even if the migrators affect same module, if the type of migrator is different, they should be considered different.
2. The `isEligible` function should be able to return `false` in case the migration has been done before. So, comparing old value with new values can help figuring out if the migrations has been done before; in that case we should prevent running the migration again.
3. The `save` function should use `cloneElement` to modify the necessary HTML code of element Gutenberg is going to compare with the saved HTML. What we seek with it is to have an equivalent code, but is not something is going to be applied on editor or frontend: is just for comparing and avoiding the Gutenberg error.
4. There are 2 ways to implement migrators: 
    1. General migrators: applied directly on the `blockMigrator` function and are migrators that are going to affect all blocks.
    2. Individual migrators: applied to individual blocks when instancing `blockMigrator`.

### Migrators testing

[…]