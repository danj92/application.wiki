# Visual Studio Code

## Plugins

 * [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) `ext install ms-python.python`
 * [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) `ext install esbenp.prettier-vscode` (for watcher scope choose `frontend/src`)
 * [TSLint](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-tslint-plugin) `ext install ms-vscode.vscode-typescript-tslint-plugin`
* [stylelint](https://marketplace.visualstudio.com/items?itemName=shinnn.stylelint) `ext install shinnn.stylelint`

## Configuration

```jsonc
"python.formatting.provider": "black",
"python.linting.mypyEnabled": true,
"python.linting.flake8Enabled": true,
"python.linting.pylintEnabled": false,
"python.linting.pep8Enabled": false,
"prettier.tslintIntegration": true,
// recommended but not required:
"editor.formatOnSave": true,
"editor.rulers": [79]
```