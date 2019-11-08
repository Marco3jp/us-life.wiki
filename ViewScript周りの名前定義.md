## 用語一覧
### Scene
ViewScript内のSectionsのことを総称してScene、シーンと呼ぶ。

### Section
ViewScript内のSectionsの各オブジェクトのことをSectionやセクション、断定的にViewSectionと呼ぶ。

### SectionType
SectionがBodyになにを表すのかを示すもの。
- TEXT: Sentence
- DIRECTION: DirectionEnum
- CONTROL: ControlEnum
- ERROR: ErrorEnum

### Sentence
セクション内のBodyに持つことのあるオブジェクトをSentence、センテンスと呼ぶ。
これはtextとbyを持ち、誰によってなにを話された(表現された)かを示す。

## SectionがTEXTの場合のViewScript構造
```
─ ViewScript
  └ Sections(Scene) = Array<ViewSection>
    └ Section = ViewSection
      └ body = Sentence
        ├ by
        └ text
```