# Blocks and MaxiBlock Component

MaxiBlock component is the main class for creating blocks on Maxi Blocks plugin. It contains a serie of methods that make the plugin work smoothly considering the enormous amount of settings and options for every block.

## Common attributes
On `./src/extensions/attributes/index.js` we found the common attributes for every block. Listed, they are:
- blockStyle => Checks if block should be under 'Dark', 'Light' or 'Custom' scope of Global Styles
- defaultBlockStyle => In case blockStyle is 'Custom', what should be the default styles, 'Dark' or 'Light'
- uniqueID => Creates a unique id for block that will be use as a class and target for creating styles
- isFirstOnHierarchy => Returns if block is the first of hierarchy or is nested inside other block
- linkSettings => Generates the object necessary for Link option on Toolbar
- hoverAnimation => ???
- hoverAnimationDuration => ??
- extraClassName => String of extra classes
- zIndex => Generates an object for every breakpoint for z-index property on block
- breakpoints => Generates an object with the default breakpoints retrieved from MaxiBlocksAPI

## Life cycle on MaxiBlock Component
1. Before block is start rendering, MaxiBlock Component checks uniqueID is really unique with the method `uniqueIDChecker`.
2. Still before block is rendered is used the method `fixProps` that has the responsability for checking the attributes that uses objects are sharing the same structure than the default ones. This prevents to have big errors because the object send to some component doesn't match with what the component needs. Also is ready to be used with handlers that should provide a solution for updates.
3. Once block has been mounted, it used the method `triggerStyles` that generates a new `meta` object that saves an object that contains targets as keys and for every target the values as sub-objects with the style properties. This is saved on MaxiBlocksAPI and used by the class 'BackEndResponsiveStyles' to generate the styles (even the responsive ones for the backend).
4. For generating this new meta object, is used different methods. The most important one for creating blocks is the getter `getObject` that expects an object with targets as keys and settings for styling as values. This object are used as argument for the class 'ResponsiveStylesResolver' that returns a updated meta object with old and new properties, and will be used as an argument for saving and displaying on the method `saveAndDisplayMeta`.
5. `saveMetaForPublished` saves the definitive styles when the post is published or updated, and doesn't overtakes the ones for previewing.
6. Last, `removeStyle` method removes the from meta object for styling the elements unmounted.

## Structuring
Blocks are normally divided into this files:
- {blockName}.js: contains the 
- attributes.js: contains all the attributes of the block; some times loads some specific attributes from data.js
- data.js (optional): contains the specific object attributes for the block.
- edit.js: contains the editor part of the block and is where MaxiBlock component is used
- inspector.js: contains the InspectorControl and all the sidebar settings options
- save.js: contains the save part of the block
- editor.scss (optional): contains the styles that affects only backend
- style.scss (optional): contains the styles that affects both backend and frontend