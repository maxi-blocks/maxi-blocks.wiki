_**This document may contain old instructions**_

# Default CSS Classes

Here's a simple guide on what the new Gutenberg Extra classes do and how to use them.

## block-editor-block-card
To get the expected Gutenberg Extra logo (as highlighted in screenshot) in the sidebar header make sure that your sidebar header has a class called 

`block-editor-block-card` 

![image](https://user-images.githubusercontent.com/34035420/79858736-eec4a880-83e0-11ea-92f3-37ff3cdc3a71.png)

## Default element row class
Every element that's taking a row should be wrapped in a div using this class `components-base-control`, it sets the default spacing for elements.

![image](https://user-images.githubusercontent.com/34035420/79859039-6b578700-83e1-11ea-8456-f93987c8e8b7.png)

## Accordion Item Headings
All accordion item headings (`<AccordionItemHeading>` component) should have one global class called `gx-accordion-tab` and their corresponding class, here's a list of classes for each item heading

* Padding / Margin - `gx-padding-tab`
* Typography / Colour - `gx-typography-tab`
* Divider - `gx-divider-tab`
* Box Settings - `gx-box-settings-tab`
* Width / Height - `gx-width-height-tab`
* Image - `gx-image-tab`
* Button - `gx-button-tab`


## Accordion Items 
All accordion items (`<AccordionItem>` component) should have one global `accordion-item` and their corresponding class, here's a list of classes for each accordion item.
* Typography / Colour - `gx-typography-item`
* Divider - `gx-divider-item`
* Box Settings - `gx-box-settings-item`
* Width / Height - `gx-width-height-item`
* Padding / Margin - `gx-padding-margin-item`
* Image - `gx-image-item`
* Button - `gx-button-item`
* Border - `gx-border-item`
* Background - `gx-background-item`

## Wrapper for accordion panel content
All accordion panel contents should be wrapped in a `<PanelBody>` which should already set this class `components-panel__body` if it doesn't have that class just add it using `className`. The class is used to provide the default padding for the accordion panel item.

## Typography 
All Typography components should have `gx-typography-control` class as default and the content of Popover component should be wrapped in a div with class called `gx-typography-popover`. You can check the Typography component on my branch (hrach-title-extra)

Here's an example of typography popover component. 

![image](https://user-images.githubusercontent.com/34035420/79862986-05bac900-83e8-11ea-86ee-052206e5c7e4.png)

## Checkboxes
If you want to use Gutenberg Extra styled Checkboxes you can assign this class `gutenberg-extra-checkbox-input`

![image](https://user-images.githubusercontent.com/34035420/79864477-98f4fe00-83ea-11ea-9bdd-02d793cc621e.png)

## Inputs
Inputs are styled globally if they are in `.gx-sidebar` scope with some minor adjustments to override theme styles. The number inputs should have their proper types set such as `number` and `text`.

## Unit Controls
To get the styles for the mini Unit Controls as seen in 'Width / Height' tab you should have an element with a class `gx-unit-control` which should contain another element with class `components-radio-control__option`.

![image](https://user-images.githubusercontent.com/34035420/79866447-dc9d3700-83ed-11ea-8f15-998a8112bf51.png)

## Buttons 
Most of the button styles are set globally if they are in `.gx-sidebar` scope however if you're still missing the styles make sure they have `components-button` class.

