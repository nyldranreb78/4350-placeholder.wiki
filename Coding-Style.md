* For Vue code style, spacing, and structuring, we are using the Prettier Formatter (https://prettier.io/docs/rationale)
* For naming conventions, we are using a select mix of basic Vue.js conventions (https://eslint.vuejs.org/rules/component-definition-name-casing.html) such as:
  - `.vue` components should be multi-worded and in `PascalCase`
    - e.g. `DynamicTimer.vue`
    - Note that `App.vue` is an exception
  - HTML attributes and classes should be in `kebab-case`
  - Variables and classes are in `camelCase`
  - We also followed directory structures and names provided by Vue upon creation of the project
* We are also using Vue Composition API for the JavaScript code in `.vue` files (https://vuejs.org/guide/extras/composition-api-faq.html)
* Some inconsistencies in directory, file, and variable naming are due to our dependencies' specific naming requirements
  - e.g. the standalone (non-Vue) version of Jest requires the test folder to be named `__tests__`
