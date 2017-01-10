inputの変更箇所を確認して、更新して良いかを問い合わせるモーダルダイアログを表示するための Vue.js コンポーネント EditForm の使い方です。

Vue.js で SPA として実装する場合はこのようなものは不要なのですが、データやページ遷移の管理を Laravel で行っているため、初期値などは Laravel から Vue に渡す必要があります。モーダルも Bootstrap の例のものを使っており、それらを組み合わせるためのものです。



# 必要なファイル
- resources/assets/js/components
  - EditButton.js
    - 変更を実施する edit-button コンポーネント
  - EditForm.js
    - 変更内容を送信するための edit-form コンポーネント。このコンポーネントで他の必要なコンポーネントを読み込む
  - EditText.js
    - 変更を監視する初期値を指定できる edit-text コンポーネント
  - EditRadio.js
    - 変更を監視する初期値を指定できる edit-radio コンポーネント
  - Modal.vue
    - モーダルダイアログのテンプレート modal
- resources/assets/js/mixin
  - editMixin.js
    - 更新の流れを処理するイベントなどを追加するミックスイン
  - editElement.js
    - EditTextやEditRadioで共通する処理をまとめたミックスイン

## webpackの設定
エントリーに edit-page.js を加えます。

```javascript
var webpack = require('webpack');

module.exports = {
    entry: {
        app: './resources/assets/js/app',
        'edit-page': './resources/assets/js/edit-page',
    },
    output: {
        filename: '[name].js'
    },
    plugins: [
        new webpack.optimize.CommonsChunkPlugin({
            names: ['common-asset']
        })
    ]
};
```
 

# 使い方
## HTMLに組み込むVueオブジェクトに mixin を追加
以下、ユーザー設定のページの例です。 Vue を生成する際に、 mixin を読み込みます。

```javascript
require('./bootstrap');
require('./components/EditForm');
var editMixin = require('./mixin/editMixin');

var UserSetting = new Vue({
    el: '#edit-page',
    mixins: [editMixin],
});
```

## Blade テンプレートへの組み込み
### フォーム
変更する input を edit-form で囲みます。さらに、その edit-form の外側を edit-page という id の div タグで囲みます。 edit-form には、 id を指定しておきます。 csrf_field を Laravel に挿入してもらう必要があるので、その宣言も忘れずに。

```html
        <div id="edit-page" class="col-md-12">
            <edit-form id="update-user-form">
                {{ csrf_field() }}
```

最後の部分に、 edit-page.js の読み込みを追加します。

```html
@section('scripts')
<script type="text/javascript" src="./js/edit-page.js"></script>
@endsection
```

### テキストボックス
テキストボックスの利用方法です。

変更する項目を表す名前は、 data-label 属性で指定できます。data-labelがない場合は、label があれば、その文字を利用します。いずれもない場合は、要素のidがそのまま表示されます。

```html
<label for="user-name" class="col-md-4 control-label">ユーザー名</label>
<div class="col-md-6">
    <edit-text text-id="user-name" init-value="{{Auth::user()->name}}" maxlength='255' size='20' @data-change="onChanged" required autofocus>
    </edit-text>
</div>
```
- text-id: input text に設定する id。必須項目
- init-value: テキストボックスに入れる初期値。必須項目
- data-label: モーダルに表示する項目名。省略すると、labelがあればその文字を、なければidを項目名として表示する
- maxlength: 最大入力文字数。省略すると255
- size: テキストボックスの幅。省略すると20
- @data-change: データが変更された時に発行されるイベント。onChangedの呼び出しを宣言する
- required: 指定すると、その text 欄は必須項目になる
- autofocus: 指定すると、ページが表示された時に、その text 欄にカーソルが移る

## 変更ボタン
変更のためのボタン。以下のように書きます。

```html
<edit-button
    id="button-update"
    :class="{disabled: isDisabled}"
    data-title="以下のように変更しますか？"
    data-url="/users/{{Auth::user()->id}}"
    v-on:show-modal="showModal($event)"
    >
    <i class="fa fa-btn fa-refresh" aria-hidden="true"></i>変更
</edit-button>
```
- id: ボタンを指定するID。必須
- :class: ボタンの有効/無効を isDisabled に割り当てるためのコード。このまま書いておく。省略不可
- data-title: モーダルダイアログのタイトルに表示する文字列。必須
- data-url: 変更する際に呼び出す URL。必須
- v-on: ボタンを押した時に呼び出す処理。そのまま書いておく。省略不可

edit-button タグで囲まれたところに、ボタンに表示する文字列を書きます。

