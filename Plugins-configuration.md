## Stylelint
* Install plugins
``` npm install stylelint -D ```
* Create a rule file for writing styles `.stylelintrc`

```
{
  "rules": {
    "indentation": 2,
    "linebreaks": "unix",
    "max-empty-lines": 1,
    "no-eol-whitespace": true,
    "no-missing-end-of-source-newline": true,
    "color-hex-case": "lower",
    "string-quotes": "single",
    "declaration-colon-space-after": "always-single-line",
    "declaration-colon-space-before": "never",
    "declaration-empty-line-before": "never",
    "declaration-block-semicolon-newline-after": "always",
    "block-no-empty": true,
    "no-duplicate-selectors": true,
    "length-zero-no-unit": true,
    "declaration-block-no-duplicate-properties": true
  }
}
```
* Add scripts to `package.json`

```
  "scripts": {
   ...
    "lint": "ng lint && node_modules/.bin/stylelint 'src/**/*.scss'",
   ...
  }
```
*  Run lint
```
 npm run lint
```
