# ViewScript
## 定義
```
interface ViewScript {
  sections: Array<ViewSection>,
  childActions?: Array<Action>
}
interface ViewSection {
  type: SentenceType,
  body: Sentence | DirectionEnum | ControlEnum,
  args?: Array<string>
}

enum SentenceType {
  TEXT, // 本文
  DIRECTION, // 演出
  CONTROL // 制御命令
}

interface Sentence {
  text: string,
  by: string
}

enum DirectionEnum {
  fadein,
  fadeout,
}

enum ControlEnum {
  endSection,
  selectChildAction,
}
```

## 本文
### 記法
これは今回のフロントエンド側が独自に拡張したViewScript記法です。間に合いそうにないのでSyntaxCheckerはありません。デバッグで壊れないようにしてください。
#### ~~\[\]\(\)~~
~~`[]()`で`[]`内を`span`タグで囲い下点線を引き、その箇所をホバーすると`()`内が表示されます。~~