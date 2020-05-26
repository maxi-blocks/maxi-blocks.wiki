This documents pretends to gives more information about how Global Styles have to work on Maxi Blocks.

## Themes, styles and elements
Maxi Blocks will have next themes:
1. Default
2. Mint
3. Elegance
4. Candy
5. Bumblebee

Each theme will have two different styles: dark and light. And every combination of theme > style we will have options for:
- Background
- Highlight
- Hover
- Paragraph
- Hyperlink (a)
- Heading 1 (h1)
- Heading 2 (h2)
- Heading 3 (h3)
- Heading 4 (h4)
- Heading 5 (h5)
- Heading 6 (h6)

## Blocks
Blocks normally have BlockStylesControl that contains two selectors: Block Styles and Default Block Styles. Block Styles selector, in case of single block or first hierarchy block, will have three options: Dark, Light and Custom. Just in Custom selected option on Block Styles selector, Default Block Styles selector will appear. Default Block Styles have two options: Dark and Light.

Parent blocks or wrapper blocks determines the styles of inner blocks in order to avoid conflicts. It means that, if parent is Dark selected on Block Styles selector, children will have just two choices on Block Styles selector: Parent or Custom. On Parent selection children will follow Parent Styles.

If Block Style selector is not on Custom option or children block is on Parent option, settings on sidebar should disappear; i.g. on Text Maxi block, if Dark style is selected, TypographyControl should disappear due to the fact that Global Styles will have control over that styling.

If Block Style selector is on Custom option, Default Block Style will appear. In that case, i.g. if Dark is selected and that block doesn't contain any Background option created, Dark style will affect it.

## Customizer
Maxi Blocks have a panel on Customizer from where Global Styles can be changed.

### Connecting Customizer and Gutenberg
Facing the fact that Customizer is a PHP based and Gutenberg is JS based, connection has been done in two ways:

#### 1. Root styling variables
First, a list of files used in this process:
* `./customizer/css/maxi-themes-styles.scss`: Assing to every {theme > style > element} a variable with a structured name like: `--#{theme}-{style}-{element}-{property}` => i.g. --#Default-dark-h1-font-family
* `customizer/css/default-styles.scss`: Assing default values to :root for every {theme > style > element } (for the moment just contents for Default theme)
* `./customizer/class_customizer_model.php`: extending Customizer class, this one retrieves the values saved from Customizer and generates an inline style that fills the main variables.

Once `./customizer/css/maxi-themes-styles.scss` stablished the variables, the layour of the process works like this:
1. In case there has not been any changes on Customizer, default style properties from `customizer/css/default-styles.scss` will affect blocks with Dark or Light option.
2. In case there has been changes on Customizer, that options will fill variables using `./customizer/class_customizer_model.php` class and will be displayed.

#### 2. API
First, a list of files used in this process:
* `./API/class-maxi-styles-api.php`: generates a custom API for Maxi Blocks that retrieves the settings saved from Customizer.
* `./src/extensions/store/index.js`: creates a store that connects Gutenberg with Maxi Blocks new API creating some methods for actions as select or dispatch.

This method connects Customizer saved settings values with Gutenberg.

