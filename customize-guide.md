Rimo はメディアサイトを構築するのに必要な様々な仕組みが提供されています。実際のカスタマイズ方法を解説します。

## テーマ共通の設定
すべてのテンプレートで共通化されている設定は `共通変数` テンプレートでおこないます。

### 全ページ共通の「meta keywords」を設定する
meta keywordsは`共通変数` テンプレートの `meta_keywords` 変数で一括変更することが可能です。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [共通変数] テンプレートモジュールを編集する
1. meta_keywords 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>共通の meta キーワードを入力してください。</mt:Ignore>
<mt:SetVarBlock name="meta_keywords">movable type,mt,テーマ,theme</mt:SetVarBlock>
```

テンプレートごとに変更する場合は、各テンプレートに記述されている meta keywords を変更してください。

### メインカラーとサブカラーを設定する
リンク色やカテゴリの背景色などを `共通変数` テンプレートで設定することができます。
webセーフカラーを入力してください。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [共通変数] テンプレートモジュールを編集する
1. main_color 変数、sub_color 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>本テーマで利用している色（メインカラー・サブカラー）です。</mt:Ignore>
<mt:SetVarBlock name="main_color">#004B9A</mt:SetVarBlock>
<mt:SetVarBlock name="sub_color">#0076BF</mt:SetVarBlock>
```

メインカラーはカテゴリの背景色やhrタグの線色で利用され、サブカラーはリンク色などで利用されます。


### Google カスタム検索を利用する
`共通変数` テンプレートの `google_search` 変数を使用することで、簡単にGoogle カスタム検索でのサイト検索を実装することができます。  

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [共通変数] テンプレートモジュールを編集する
1. google_search 変数にカスタム検索のIDを入力する
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>Google カスタム検索 IDを入力してください。</mt:Ignore>
<mt:SetVarBlock name="google_search"></mt:SetVarBlock>
```

![rimo-image01](https://user-images.githubusercontent.com/8991793/27954693-10e570ce-634c-11e7-8f49-52865ac400da.png)

初期状態では `google_search` 変数は空になっています。`google_search` 変数にカスタム検索のIDを入力することで、サイドバー最上部に検索窓が表示されます。