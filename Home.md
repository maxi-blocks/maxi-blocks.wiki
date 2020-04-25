Welcome to the gutenberg-extra wiki for developers!

[All PSD for development](https://drive.google.com/open?id=1EfpG-YTwHcyskWaw_B6QJ0Oyfg-hw_U1&authuser=kyra@yeahcan.com&usp=drive_fs)

The list of topics is on the right ----->

---------------------------------------------------
Active Components

Component | Status | Last update | Issues/Project | Comments
--- | --- | --- | --- | ---
[`AccordionControl`](https://github.com/yeahcan/gutenberg-extra/wiki/AccordionControl-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/14) | -
[`AlignmentControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Alignment-Control-Component) | `OK` | 24/04/20 | - | -
[`BackgroundControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Background-Control-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/2) | Uses PopoverControl, ColorControl, ImageUploaderControl and SizeControl
[`BlockStylesControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Block-Styles-Control-Component) | `OK` | 24/04/20 | - | -
[`BorderControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Border-Control-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/10) | Uses Dimension Control component
[`BoxShadowControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Box-Shadow-Control-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/7) | -
[`Button components`](https://github.com/yeahcan/gutenberg-extra/wiki/Button-Components) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/4) | Uses AlignmentControl, FullSizeControl, ColorControl, PopoverControl, BoxShadowControl, TypographyControl, BorderControl, DimensionsControl and LinkedButton
[`CheckBoxControl`](https://github.com/yeahcan/gutenberg-extra/wiki/CheckBox-Control-Component) | `OK` | 24/04/20 | - | -
[`ColorControl`](https://github.com/yeahcan/gutenberg-extra/wiki/ColorControl-Component) | `OK` | 24/04/20 | - | Uses Checkbox
[`CustomCSSControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Custom-CSS-Control-Component) | `Not functionally` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/9) | -
[`DimensionsControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Dimensions-Control-Component) | `OK` | 24/04/20 | - | -
[`Divider components`](https://github.com/yeahcan/gutenberg-extra/wiki/Divider-Components) | `OK` | 24/04/20 | - | Uses CheckBoxControl, ColorControl and SizeControl
[`FontFamilySelector`](https://github.com/yeahcan/gutenberg-extra/wiki/Font-Family-Selector-Component) | `OK` |  24/04/20 | - | -
[`FontLevelControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Font-Level-Control-Component) | `OK` | 24/04/20 | - | -
[`FullSizeControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Full-Size-Control-Component) | `OK` | 24/04/20 | - | Uses SizeControl
[`HoverAnimationControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Hover-Animation-Component) | `OK` | 23/03/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/8) | -
[`ImageCropControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Image-Crop-Control-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/5) | -
[`ImagePositionControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Image-Position-Control-Component) | `OK` | 24/04/20 | - | -
[`Image components`](https://github.com/yeahcan/gutenberg-extra/wiki/Image-Components) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/6)| Uses BorderControl, AlignmentControl, SizeControl, PopoverControl, ColorControl and BoxShadowControl 
[`ImageUploaderControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Image-Uploader-Control-Component) | `OK` | 24/04/20 | - | -
[`LinkOptionsControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Link-Options-Control-Component) | `OK` | 24/04/20 | - | Uses CheckBoxControl
[`LinkedButton`](https://github.com/yeahcan/gutenberg-extra/wiki/Linked-Button-Component) | `OK` | 24/04/20 | [1](https://github.com/yeahcan/gutenberg-extra/issues/39) | Uses PopoverControl
[`SizeControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Size-Control-Component) | `OK` | 24/04/20 | - | -
[`PopoverControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Popover-Control-Component) | `OK` | 24/04/20 | - | -
[`TypographyControl`](https://github.com/yeahcan/gutenberg-extra/wiki/Typography-Control-Component) | `OK` | 24/04/20 | [Project](https://github.com/yeahcan/gutenberg-extra/projects/1) | Uses FontFamilySelector, TextShadowControl and PopoverControl

-----------------------
Non-documented Components

1. TextShadowControl
2. DeviceSelectorControl
3. NormalHoverControl

In case of documentation need, ask by issue.

-----------------------
Re-exporting Files

Refer importing from:
- Components: `./src/components.js` (*)
- Icons: `./src/icons.js`

(*) Importing on components using this re-exporting file will end on error. On components import from it's native folder.

-----------------------
Deprecated Components

Component | Status | Last update | Issues/Project | Comments
--- | --- | --- | --- | ---
[`Font Popover`](https://github.com/yeahcan/gutenberg-extra/wiki/Font-Popover-Component) | `Deprecated` | 12/03/20 | - | Use Typography component instead
[`Gradient Picker`](https://github.com/yeahcan/gutenberg-extra/wiki/Gradient-Picker-Popover-Component) | `Deprecated` | ? | - | Use ColorControl instead
[`Icons`](https://github.com/yeahcan/gutenberg-extra/wiki/Icons-Component) | `?` | ? | - | -
`Padding and Margin` | `Deprecated` | - | - | -
