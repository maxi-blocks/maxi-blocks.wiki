Extracted from [this issue](https://github.com/yeahcan/maxi-blocks/issues/371)

## Enviorment
- WordPress: min. version 5.5.3
- Gutenberg: min. version 7.6 (included on WP 5.5)
- React Developer Tools
- 'wp-config.php': enable [script debuggin](https://wordpress.org/support/article/debugging-in-wordpress/#script_debug)
- VSCode
- Git: min. version 2.20.1
- NPM: min.version 6.14.6
- PHP (local): min.version 7.3

## Standards
(is necessary to config '.eslintrc.json' and ESLint, Prettier and Airbnb)
- Order of imports: 
1. WordPress dependencies 
2. Internal dependencies 
3. External dependencies
4. Styles and Icons
- Internationalization: `__('X', 'maxi-blocks')
- [Styling conventions](https://github.com/yeahcan/maxi-blocks/wiki/Styling-convention)

## Habits
- Update documentation (@javadsamiee commented to do every Friday)
- On branching: one issue, one branch. Is easier and helpful if every branch just works one issue: that way is easier to merge and somebody can start working that branch and after somebody can follow it without mixing code.
- PR to be update: doing Pull Request is not just for reviewing and fixing errors, is a good way to understand others code and to understand the plugin better and holistic.
- PR description: on Pull Request would be good to have a little description about what we expect from it and to comment status.
- Remove console.log() after finish the work
- it's better to use ` instead of ' 
```
'hover-animation-'+hoverAnimation
`hover-animation-${hoverAnimation}`
```


These are just ideas, let's share opinions about and populate this list 👍 
