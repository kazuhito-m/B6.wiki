Tips
===

## nuxt.jsでソース階層を一つ下げる

1. [これ](https://qiita.com/miiiii/items/7d79f4f02303e8e486e3) と似た感じでプロジェクトを作成する(例として `./src` とする)
0. `nuxt.config.ts` に以下を追加する

```javascript
export default {
  ...
  srcDir: '/src'
}
```      