# @handsontable/vue

## Installation

To install this wrapper to be used with [Handsontable](https://github.com/handsontable/handsontable/), follow these step-by-step instructions:

1. Install the wrapper

We suggest doing it using `npm`, by running;
```bash
npm install @handsontable/vue
```

**Important:** The wrapper doesn't contain `Handsontable`, so you'll need to install it separately:
```bash
npm install handsontable
```

If you'd rather download it directly, you can also use the `.js` files from the `./dist/ce/` directory in this repository.

2. Import it in your code

You can simply import it:
```js
import HotTable from '@handsontable/vue';
```
and it's ready to be used in your Vue app, for example:

```vue
<template>
  <div id="hot-preview">
    <HotTable :settings="hotSettings"></HotTable>
  </div>
</template>

<script>
  import HotTable from '@handsontable/vue';
  import Vue from 'vue';

  export default {
    data: function() {
      return {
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
```

**Important:** As `Handsontable` is not a part of this wrapper, you'll need to import it's `.css` files separately, in any way you like.
The full `.css` pack is located in the `./dist/` directory of the `handsontable` package. (For example: `/node_modules/handsontable/dist/handsontable.full.css`).
