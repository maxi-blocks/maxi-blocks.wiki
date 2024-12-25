# Adding a new path alias

This guide outlines the steps required to add a new path alias to be used inside maxi. For this example, we will add an alias for a `hooks` directory located inside the `src` directory.

## Steps to Add a New Path Alias

### 1. Update `webpack.config.js`
To register the new alias in Webpack, update the `alias` section as shown below:

```javascript
const blocksConfig = {
	...
	resolve: {
		...
		alias: {
			...defaultConfig.resolve.alias,
			'@blocks': resolve(__dirname, 'src/blocks'),
			'@components': resolve(__dirname, 'src/components'),
			'@css': resolve(__dirname, 'src/css'),
			'@editor': resolve(__dirname, 'src/editor'),
			'@extensions': resolve(__dirname, 'src/extensions'),
			'@maxi-icons': resolve(__dirname, 'src/icons'),
			'@maxi-core': resolve(__dirname, 'core'),
			// Add this line for the hooks alias
			'@hooks': resolve(__dirname, 'src/hooks'),
		},
		...
	},
	...
};
```

### 2. Update `jsconfig.json`
Updating `jsconfig.json` ensures that VSCode recognizes the new alias for intellisense support.

```json
{
	"compilerOptions": {
		...
		"paths": {
			"@blocks": ["src/blocks"],
			"@blocks/*": ["src/blocks/*"],
			"@components": ["src/components"],
			"@components/*": ["src/components/*"],
			"@css": ["src/css"],
			"@css/*": ["src/css/*"],
			"@editor": ["src/editor"],
			"@editor/*": ["src/editor/*"],
			"@extensions": ["src/extensions"],
			"@extensions/*": ["src/extensions/*"],
			"@maxi-icons": ["src/icons"],
			"@maxi-icons/*": ["src/icons/*"],
			"@maxi-core/*": ["core/*"],
			// Add these lines for the hook alias
			"@hooks": ["src/hooks"],
			"@hooks/*": ["src/hooks/*"]
		}
	}
}
```

### 3. Update `jest-unit.config.js`
This step ensures Jest can correctly map the alias when running tests.

```javascript
module.exports = {
	...
	moduleNameMapper: {
		'^@blocks$': '<rootDir>/src/blocks',
		'^@blocks/(.*)$': '<rootDir>/src/blocks/$1',
		'^@components$': '<rootDir>/src/components',
		'^@components/(.*)$': '<rootDir>/src/components/$1',
		'^@css$': '<rootDir>/src/css',
		'^@css/(.*)$': '<rootDir>/src/css/$1',
		'^@editor$': '<rootDir>/src/editor',
		'^@editor/(.*)$': '<rootDir>/src/editor/$1',
		'^@extensions$': '<rootDir>/src/extensions',
		'^@extensions/(.*)$': '<rootDir>/src/extensions/$1',
		'^@maxi-icons$': '<rootDir>/src/icons',
		'^@maxi-icons/(.*)$': '<rootDir>/src/icons/$1',
		'^@maxi-core/(.*)$': '<rootDir>/core/$1',
		// Add these lines for the hooks alias
		'^@hooks$': '<rootDir>/src/hooks',
		'^@hooks/(.*)$': '<rootDir>/src/hooks/$1',
	},
};
```