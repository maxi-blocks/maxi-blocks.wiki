# Styling API

Styling API is the responsable of retrieving styles not just for frontend, for backend too, considering the [responsive styles](https://github.com/yeahcan/maxi-blocks/wiki/Responsive-and-breakpoints#displaying-responsive-on-backend). 
Is recommended to have read and understood [Blocks and MaxiBlock Component article](https://github.com/yeahcan/maxi-blocks/wiki/Blocks-and-MaxiBlock-component)

## MaxiBlocksAPI
On the path `./API/class-maxi-blocks-api.php` we found the MaxiBlocksAPI. For styling it creates a new option for every post that contains an array with 2 options:
- '_maxi_blocks_styles': saves the styles for published posts.
- '_maxi_blocks_styles_preview': normally saved on this one, retrieve the styles just for previewing.
It contains two routes, one for GET and another for POST. So, this is the way styles are saved and loaded.

## MaxiBlocksStore
In order to generate the connection between blocks and MaxiBlocksAPI has been generated a store for MaxiBlocks. It contains a selector for GET from API, and a dispatcher for POST to API:
- select('maxiBlocks').receiveMaxiStyles(): retrieve the last state of the styles.
- dispatch('maxiBlocks').saveMaxiStyles(): modifies and sends to API the last state of the styles.

## Main object and manipulators
As commented on the point num. 4 of [Life cycle on MaxiBlock Component](https://github.com/yeahcan/maxi-blocks/wiki/Blocks-and-MaxiBlock-component#life-cycle-on-maxiblock-component), MaxiBlock component uses the class 'ResponsiveStylesResolver' for extend/update the object that will be saved on MaxiBlocksAPI with the styles information. The object this class retrieves has this structure:
````` 
{
    text-maxi-1: {
        breakpoints: {
            general: xxxx,
            xl: xxxx,
            l: xxxx,
            m: xxxx,
            s: xxxx,
            xs: xxxx,
        },
        content: {
            Background: {
                general: {
                    'background-color': '#fff'
                },
                m: {
                    'background-color': '#000'
                },
            }
        }
    }
}
`````
In this example, the element with the class 'text-maxi-1' will have two different background: one with #fff that will affect all screens until it arrives to the 'M' breakpoint value where it will change to #000. 

## Styles on backend
As commented on the point num. 3 of [Life cycle on MaxiBlock Component](https://github.com/yeahcan/maxi-blocks/wiki/Blocks-and-MaxiBlock-component#life-cycle-on-maxiblock-component), MaxiBlocks component displays the styles ones the meta is saved using the MaxiBlocksStore dispatch action for it. In this case it uses the class `BackEndResponsiveStyles` for updating the element '<style>' appended on the head for retrieving styles. For more information, please referr to [Displaying responsive on backend
](https://github.com/yeahcan/maxi-blocks/wiki/Responsive-and-breakpoints#displaying-responsive-on-backend)

## Styles on frontend
In case of frontend, the plugin uses a similar class than `BackEndResponsiveStyles` but in PHP language and with real '@media'. This class can be found `./src/includes/classes/class-responsive-frontend-block-styles.php` and is the responsable to generate a '<style>' element on the head when frontend and to load the fonts.