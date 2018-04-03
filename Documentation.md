# Vue img enhanced - Documentation

[![npm](https://img.shields.io/npm/v/vue-img-enhanced.svg)](https://www.npmjs.com/package/vue-img-enhanced) [![vue2](https://img.shields.io/badge/vue-2.x-brightgreen.svg)](https://vuejs.org/)

> A Vue.js Plugin

## Installation

```bash
npm install --save vue-img-enhanced
```

## Usage

### Bundler (Webpack, Rollup)

```js
import Vue from 'vue'
import VueImg from 'vue-img-enhanced'
// You need a specific loader for CSS files like https://github.com/webpack/css-loader
import 'vue-img-enhanced/dist/vue-img-enhanced.css'

Vue.use(VueImg)
```

### Browser

```html
<!-- Include after Vue -->
<!-- Local files -->
<link rel="stylesheet" href="vue-img-enhanced/dist/vue-img-enhanced.css"></link>
<script src="vue-img-enhanced/dist/vue-img-enhanced.js"></script>

<!-- From CDN -->
<link rel="stylesheet" href="https://unpkg.com/vue-img-enhanced/dist/vue-img-enhanced.css"></link>
<script src="https://unpkg.com/vue-img-enhanced"></script>
```

### Usage
```html
<v-img-enhanced 
    src="{high res source}"
    blur-src="{low res source}"
></v-img-enhanced>
```
> Make sure that low res and high res sources have the same ratio for the best experience

#### Custom loader is also supported through `slots`
```html
<v-img-enhanced 
    src="{high res source}"
    blur-src="{low res source}"
>
    <template slot="progressbar" slot-scope="{ value }">
        <span>{{ value }}</span>
    </template>
</v-img-enhanced>
```

### Events
| Event         | Parameters      |
| :------------ | ---------------:|
| onload        | `imgSrc`        |
| onerror       | `xhr`           |
| onprogress    | `progress`      |

### Element
| Paramenters     | Type                                    |
| :-------------- | :---------------------------------------|
| `src`           | String *required*                       |
| `blur-src`      | String                                  |
| `width`         | String                                  |
| `blur`          | Number ('px' gets appended to it after) |

## License

[MIT](http://opensource.org/licenses/MIT)
