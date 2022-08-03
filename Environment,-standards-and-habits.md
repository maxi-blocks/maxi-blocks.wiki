Extracted from [this issue](https://github.com/yeahcan/maxi-blocks/issues/371)

## Environment
- WordPress: min. version 5.9
- Gutenberg: min. version 9.9 (included on WP 5.9)
- React Developer Tools
- 'wp-config.php': enable [script debugging](https://wordpress.org/support/article/debugging-in-wordpress/#script_debug)
- Git: min. version 2.20.1
- NPM: min.version 6.14.6
- PHP (local): min.version 7.3
- VSCode
- VSCode mandatory extensions:
1. Beautify
2. ESLint
3. Prettier
4. Editor config for VS Code
- VSCode recommended extensions:
1. Alphabetical sorter
2. Auto rename tag
3. Bracket pair colorizer
4. Code spell checker
5. VS Code ES7 React/Redux/React-Native/JS snippets
6. GitLens
7. Live share
8. Nest comments
9. npm
10. npm intellisense
11. Path intellisense
12. SCSS formatter

## Docker and localhost
The easiest way to create a localhost environment for WP/Gutenberg/Maxi is to use Docker containers. For that, it is necessary to have Docker installed first. Then use [`wp-env` dependency](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/). Apart from Docker, no need to install anything else, just follow next steps:
1. Open VSCode and ensure all node modules are installed on Maxi workspace
2. In console, write `npm run wp-env start` and wait for the confirmation message.
3. Open `localhost:8888` to see the WP environment, or `localhost:8888/wp-admin` to enter backend
4. To stop, use the following console command: `npm run wp-env stop`; to restart: `npm run wp-env restart` and to remove everything: `npm run wp-end destroy`.
Some comments:
1. Working with this method ensures everyone is working with the same conditions as the environment is configured from the Maxi plugin.
2. To work with E2E tests, it is necessary to use this method as tests are running on `localhost:8889` (parallel to `8888`).
3. User is `admin` and password is `password`.

## PHP linter
In order to keep same code standards on PHP, we decided to follow the `PSR2` standard. For it, we use [PHP-CS-Fixer](https://github.com/junstyle/vscode-php-cs-fixer) that requires some manual implementations. One is the extension of our `settings.json` file with these properties:
```json
    "php-cs-fixer.executablePath": "",
    "php-cs-fixer.rules": "@PSR2",
    "php-cs-fixer.allowRisky": false,
    "php-cs-fixer.pathMode": "override",
    "php-cs-fixer.exclude": [],
    "php-cs-fixer.autoFixByBracket": true,
    "php-cs-fixer.autoFixBySemicolon": false,
    "php-cs-fixer.formatHtml": false,
    "php-cs-fixer.documentFormattingProvider": true,
    "php-cs-fixer.onsave": true,
    "[php]": {
        "editor.defaultFormatter": "junstyle.php-cs-fixer",
        "editor.formatOnSave": true
    }
```
And also download the [`phar` file](https://cs.symfony.com/doc/installation.html), paste it on `./.vscode` folder and update `executablePath` setting on `settings.json` with the path to that file. With it, the PHP linter should work and ensure we all save with same format.

## Standards
(It is necessary to config '.eslintrc.json' and ESLint, Prettier and Airbnb)
- Order of imports: 
1. WordPress dependencies 
2. Internal dependencies 
3. External dependencies
4. Styles and Icons
- Internationalization: `__('X', 'maxi-blocks')
- [Styling conventions](https://github.com/yeahcan/maxi-blocks/wiki/Styling-convention)

## Habits
- Update documentation regularly

### Branches
- On branching: one issue, one branch. This is easier, and helpful if every branch works as a single issue; that way it's easier to merge, and one can start working on the branch, and after somebody else can follow it without mixing the code.
### PRs
- When creating a PR, it is important to write a proper description. If something was fixed for an issue, describe it clearly. Also, if necessary, explain how to test the implementation, and if it needs any special actions taken (npm install, clean the SC from the db, etc...)
- In case the PR is not ready to be reviewed, make it a draft
- When reviewing a PR, it is recommended to check both the code itself and the frontend functionality
- At least 2 approvals are necessary before merging; one has to be from Svitlana or Josh.
- PR must pass the tests, and branch must not conflict with the main branch
- Doing Pull Request is not just for reviewing and fixing errors, but a good way to understand others' code, and to understand the plugin better.

### Other
- Remove console.log() after finishing the work
- it's better to use ` instead of ' 
```
'hover-animation-'+hoverAnimation
`hover-animation-${hoverAnimation}`
```


These are just ideas, let's share opinions about and populate this list 👍 
