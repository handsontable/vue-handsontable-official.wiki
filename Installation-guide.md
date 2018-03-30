## Table of contents
1. [Installation ](#installation)
2. [Basic usage](#basic-usage)
3. [Examples](#examples)
4. [License](#license)
5. [Contact](#contact)
6. [Other wrappers](#other-wrappers)

## Installation

The installation process is slightly different, depending on whether you're using [Handsontable](https://github.com/handsontable/handsontable/) or [Handsontable Pro](https://github.com/handsontable/handsontable-pro/).
For detailed instructions, see their respective `README` files:

- [Installation with Handsontable CE](https://github.com/handsontable/vue-handsontable-official/wiki/Installation-with-Handsontable-CE)
- [Installation with Handsontable Pro](https://github.com/handsontable/vue-handsontable-official/wiki/Installation-with-Handsontable-Pro)

## Basic usage
The wrapper creates a `<HotTable>` component. You can use it just like any other Vue component. For example:

```vue
<template>
  <div id="hot-preview">
    <HotTable :root="root" :settings="hotSettings"></HotTable>
  </div>
</template>

<script>
  import HotTable from '@handsontable/vue'; // or `import HotTable from '@handsontable-pro/vue';` for the Pro version
  import Vue from 'vue';

  export default {
    data: function() {
      return {
        root: 'test-hot',
        hotSettings: {
          data: [['sample', 'data']],
          colHeaders: true
        }
      };
    },
    components: {
      HotTable
    }
  }
</script>

<style src="../node_modules/handsontable/dist/handsontable.full.css"></style>
<style>
  #test-hot {
    width: 600px;
    height: 400px;
    overflow: hidden;
  }
</style>
```

Note, that you can pass options to Handsontable either as:
* individual component properties
```jsx
<HotTable root="hot-example" :data="hotData" :rowHeaders="true"/>
```
* an object passed to a single `settings` property
```jsx
<HotTable root="hot-example" :settings="settingsObject" />
```

The `root` property declares the `id` of the root element for the table. It is optional - if it isn't provided, the table will get a randomly generated `id`.

## Examples
- https://codepen.io/js-ziggle/pen/pLaaVj - A simple `@handsontable/vue` implementation.

## License
`vue-handsontable-official` is released under the [MIT license](https://github.com/handsontable/vue-handsontable-official/blob/master/LICENSE).
Copyrights belong to Handsoncode sp. z o.o.

## Contact
Feel free to give us feedback on this wrapper using this [contact form](https://handsontable.com/contact.html) or write directly at hello@handsontable.com.

## Other Wrappers
Handsontable comes with more wrappers and directives for popular frameworks:

- [hot-table](https://github.com/handsontable/hot-table) (Polymer - WebComponents)
- [ngHandsontable](https://github.com/handsontable/ngHandsontable) (Angular 1)
- [angular-handsontable](https://github.com/handsontable/angular-handsontable) (Angular)
- [react-handsontable](https://github.com/handsontable/react-handsontable) (React)