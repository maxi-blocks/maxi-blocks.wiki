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

## Structuring
Styles structure follow this rules:
- editor.scss: this files just affect on backend
- style.scss: this files affect both backend and frontend

All common styles are set on './src/css' and follow this organization:
- editor.scss: contains all 'imports', general settings, editor settings, etc... for just backend
- inserter-card.scss: styles for BlockCard and BlockInserter
- library-button-modal.scss: styles for library button
- native-components.scss: styles that affect to Gutenberg native components inside MaxiBlocks components
- style.scss: common styles that affect frontend

## Order
Following this [declaration order](https://github.com/necolas/idiomatic-css#declaration-order) for CSS, we have agreed on following next order to make easier the read of styling code:
1. Positioning 
2. display / box model  
3. colors (including bg)  
4. typography 
5. border 
6. transitions / animations  
7. specific/others