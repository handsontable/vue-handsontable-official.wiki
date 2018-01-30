# `vue-handsontable-official` installation guide
1. [Basic installation](#basic-installation)
2. [With Handsontable Community Edition](#handsontable-community-edition)
3. [With Handsontable Pro](#handsontable-pro)

<br>

## Basic installation
To install the component, use our npm package:
```
npm install vue-handsontable-official
```

(If you don't want to use `npm`, you can always clone the [vue-handsontable-official repo on Github](https://github.com/handsontable/vue-handsontable-official) and use the `HotTable.vue` file located in the `/src/` directory.)

**Please note, that since version `1.1.0`, you'll need to install `handsontable` separately, alongside the wrapper!**
```
npm install handsontable
```
<br>

## Handsontable Community Edition
Using `vue-handsontable-official` with [Handsontable Community Edition](https://github.com/handsontable/handsontable) is pretty straightforward.
In the example below, we're going to use [Webpack](https://github.com/webpack/webpack) along with [Babel](https://babeljs.io/) to build a simple Vue app.


If you have any trouble with this example, please take a look at the `/demo/` directory in the `vue-handsontable-official` repo - it's a live (and extended) version of the setup we're going through here.

#### `index.html`
Alright! Firstly, let's setup a simple HTML page:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>vue-handsontable-official test</title>
</head>
<body>

<div id="sampleApp">
  <SampleApp></SampleApp>
</div>

</body>
</html>
```

Note, that we've created a `div` with `id="sampleApp"` and a `SampleApp` tag inside it. 
The Handsontable instance will be eventually mounted there.

#### `sampleApp.vue`
Let's create a `sampleApp.vue` file, a component with a child-component of `HotTable` (imported from `vue-handsontable-official`).
Simple setup would include:

```vue
<template>
  <div id="example-container" class="wrapper">
      <HotTable :root="root" :settings="hotSettings"></HotTable>
  </div>
</template>

<script>
  import HotTable from 'vue-handsontable-official';
  import Vue from 'vue';

  export default {
    data: function() {
      return {
        root: 'test-hot',
        hotSettings: {
          data: yourDataObject,
          colHeaders: true
        }
      };
    },
    name: 'SampleApp',
    components: {
      HotTable
    }
  }
</script>

<style>
  #test-hot {
    width: 600px;
    height: 400px;
    overflow: hidden;
  }
</style>
```

There are a few important elements here:
* Import `HotTable` and `Vue`:
```javascript
  import HotTable from 'vue-handsontable-official';
  import Vue from 'vue';
```
* Mount the `HotTable` element and pass `root` and `settings` properties through it. Both of them are defined in the `data` property of the component definition. 
```
<HotTable :root="root" :settings="hotSettings"></HotTable>
```

* The data definition:
``` data: function() {
      return {
        root: 'test-hot',
        hotSettings: {
          data: yourDataObject,
          colHeaders: true
        }
      };
    },
```
It's worth noting here, that you can pass all the Handsontable settings either individually (for example, `:colHeaders="colHeaders"` etc) or as a part of a bulk `settings` object, just like in this example.
* Include the `HotTable` component:
```
components: {
    HotTable
}
```

#### `index.js`
This will be an entry point for building with Webpack. Let's define it as:
```javascript
import Vue from 'vue';
import SampleApp from './sampleApp.vue';

Vue.component('sampleapp', SampleApp);

new Vue({
  el: '#sampleApp',
});
```

#### `webpack.config.js`
Simply point your `entry` property to `index.js` and use a standard babel/vue setup. 

When you're done with that, build a package using `webpack`, include the resulting bundle file in your HTML page, and everything should be ready.

<br>

## Handsontable Pro
To make `vue-handsontable-official` work with Handsontable Pro, recreate all the steps from the [Community Edition tutorial above](#handsontable-community-edition), along with these changes:

* The `vue-handsontable-official` component expects Handsontable to be available as a `handsontable` package, which causes a problem, because the Pro version installs itself as `handsontable-pro`. To go over this hiccup, add this section to `webpack.config.js`:
```js
module.exports = {
  // ...
  resolve: {
    alias: {
      handsontable: path.resolve(__dirname, 'node_modules/handsontable-pro')
    }
  },
  // ...
}
```
where `'node_modules/handsontable-pro'` is the path to the location of `handsontable-pro`. If it's installed to a different directory than *node_modules*, please change it.
