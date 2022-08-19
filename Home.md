『作って学ぶ Next.js/React Webサイト構築』のサポートwiki です。
変更等があれば追加していきます。

## セットアップPDF

#### ver.1.1 ［2022年8月19日更新］
- P.2にPDFの使い方を追加しました。

## 初版第1刷の正誤情報
［2022年8月17日更新（P.21、313の情報を追加）］

#### P.21　右下のデータ
- 誤： 
```
{"div", {class: "contents"}, 
    {"h1", null, "Hello"}, 
    {"p", null, "こんにちは"}, 
    {"footer", null, "by CUBE"}}
```
- 正： 
```
{"div", {class: "contents"}, 
   [{"h1", null, "Hello"}, 
    {"p", null, "こんにちは"}, 
    {"footer", null, "by CUBE"}]}
```

#### P.69　header.jsとfooter.jsのコード
- 誤： import Logo from './logo'
- 正： import Logo from 'components/logo'

#### P.77　一番下のCSSコード
- 誤： .text :global(.subtitle) {
- 正： .text :global(.title) {

#### P.274, 275　CSSコードの右下のファイル名
- 誤： styles/pagination.module.css
- 正： styles/posts.module.css

#### P.313　コード
- 誤： import Accordion from 'components/accordion-anim'
- 正： import Accordion from 'components/accordion'
