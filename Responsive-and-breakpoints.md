# Responsive and Breakpoints
Responsive UX is based mostly on ResponsiveSelector component on `./src/components/responsive-selector/index.js` which bases its state on the selectors and dispatch related with `previewDeviceType` of Gutenberg native. Breakpoints, for its part, are retrieved from MaxiBlocksAPI using the MaxiBlocksStore selector `receiveMaxiBreakpoints`.

## Responsive structure
Extracted from [this comment](), the basic structure would look like:
````
- General means that affects all VALUES
- XS means smaller than VALUE
- S means smaller than VALUE
- M means smaller than VALUE
- L means smaller than VALUE
- XL means smaller than VALUE
- XXL means bigger tan XL
````
The values for this schema are a discusion on [#244](https://github.com/yeahcan/maxi-blocks/issues/244).

## Displaying responsive on backend
When changing responsive screen on backend using ResponsiveSelector component, first, stored state for `previewDeviceType` is modified and takes the new screen size responsive. The names are: general, xxl, xl, l, m, s and xs. In second place, the element that wraps the editor (`.edit-post-visual-editor.editor-styles-wrapper`) gets, on one hand, an inline style with a width equal to the responsive screen breakpoint default size; in the other hand, receives an attribute 'maxi-blocks-responsive' with the responsive breakpoint name. So, in case user clicks on XL, the element that wraps the editor would take a width equal to XL breakpoint width and an attribute called 'maxi-blocks-responsive' with XL as a value.
Is important to know that `BackEndResponsiveStyles`, a class responsable for styling on backend, instead of creating breakpoints with `@media` generates breakpoints based on this new options gave to the editor's wrapper element. It generates a element, for example, like this for XL:
`````
.edit-post-visual-editor.editor-styles-wrapper[maxi-blocks-responsive="xl"] .${target},
.edit-post-visual-editor.editor-styles-wrapper[maxi-blocks-responsive="l"] .${target},
.edit-post-visual-editor.editor-styles-wrapper[maxi-blocks-responsive="m"] .${target},
.edit-post-visual-editor.editor-styles-wrapper[maxi-blocks-responsive="s"] .${target},
.edit-post-visual-editor.editor-styles-wrapper[maxi-blocks-responsive="xs"] .${target}{
   /*Here comes the styles*/
}
`````
that generates the same effect than having `@media` but for the responsive.
XXL has another behaviour: the difference with the rest of responsive stages different than General is that, insted of being a point until the styles will affect, is a point from where the style will affect. So, styles set on XXL will affect bigger screens than XL; in some way will affect screens bigger than XXL+1.

## Breakpoints
Breakpoints are set using [Common Attributes](https://github.com/yeahcan/maxi-blocks/wiki/Blocks-and-MaxiBlock-component#common-attributes) retrieving its default values from MaxiBlocksAPI and the selector method from MaxiBlocksStore `receiveMaxiBreakpoints`. But, as attribute of the block, they can be changed manually and set different from defaults. This permits better customization for breakpoints. They can be changed using ResponsiveControl that normally can be found on Advanced tab.

## DeviceType
Blocks includes normally a way to get 'deviceType' prop. Sometimes is used a 'withSelect' higher order function to get it on `edit.js` and sometimes is get on `inspector.js` using a 'useSelect' (the difference is obvius: first file uses a class and second a function, so is need a hook). This property is a native Gutenberg one that returns the status of the responsive preview on the backend, and is used to know the exact point where the plugin is in responsive stage aspect. Is also sended on some components as 'breakpoint' property to be used for loading/saving responsive options.