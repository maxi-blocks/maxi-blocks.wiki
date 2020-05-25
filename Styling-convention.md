This document pretends to group all the conventions to follow in Maxi Blocks developing.

## BEM methodology
In order to keep an homogeneous and standardized, Maxi Block will follow [BEM Methodology](https://en.bem.info/methodology/) as [WP Gutenberg](https://developer.wordpress.org/block-editor/contributors/develop/coding-guidelines/) also recommends for its developing.

## Prefix and standards
All Maxi Blocks classes will be prefixed by `maxi-`. 

## Tree example
```
maxi-block maxi-image-block
  maxi-image-block__settings
       maxi-image-block__settings__upload-button
       maxi-image-block__settings__wp-image
          maxi-image-block__settings__wp-image--uploaded
          maxi-image-block__settings__wp-image--hidden
```

## Measures
Depending the property, will be displayed different measures:
- Font size: px, em, %, vw
- Border: px, %, vw
- Border-radius: px, %
- Width: px, %, vw
- Padding / Margin: px, %, vw