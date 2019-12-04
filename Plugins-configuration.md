## Stylelint
Install plugins\
``` npm install stylelint -D ``` \
Create a rule file for writing styles `.stylelintrc`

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
Add scripts to `package.json`

```
  "scripts": {
   ...
    "lint": "ng lint && node_modules/.bin/stylelint 'src/**/*.scss'",
   ...
  }
```
 Run lint
```
 npm run lint
```
## json-server
```
npm install json-server -D
```
Create `db.json`
```
{
  "people": [
    {
      "id": 0,
      "name": "Jon"
      "avatar": "http://"
    }
  ]
}
```

Run server with data (`db.json`)
```
json-server db.json
```
Type s + enter at any time to create a snapshot of the database

## Faker
Create fake data
```
npm install faker -D
```
Create `generate.js`
```
module.exports = function() {
  const faker = require('faker');
  const data = {
    people: Array.from({ length: 4 }, (_, n) => {
      return {
        id: n,
        name: faker.name.findName(),
        avatar: faker.internet.avatar(),
      };
    }),
  };
  return JSON.parse(JSON.stringify(data));
};
```
Run server with fake data
```
json-server generate.js
```