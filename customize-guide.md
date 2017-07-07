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

### 記事一覧の件数を設定する
記事一覧に表示する記事数を `共通変数` テンプレートで設定することができます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [共通変数] テンプレートモジュールを編集する
1. entries_per_page 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>記事の一覧に表示する件数を指定してください。</mt:Ignore>
<mt:SetVarBlock name="entries_per_page">12</mt:SetVarBlock>
```

RimoのTOPページとカテゴリアーカイブにはdata-apiとjavascriptによる無限スクロールが実装されています。
表示する件数が少ないと無限スクロールのイベントが発火しない場合がありますので、10件以上を推奨します。


### OGPで使用する Facebook の AppID を設定する
Facebook の AppID を設定すれば、Open Graph が利用できるようになります。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. fb_app_id 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>OGP で利用する Facebook の AppID や、ツイートに含める Twitter のアカウントを記述します。</mt:Ignore>
<mt:SetVarBlock name="fb_app_id"></mt:SetVarBlock>
```

### Twitter の ツイート元を設定する
ツイートボタンからツイートするときのツイート元を指定できます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. twitter_via 変数を書き換える
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:SetVarBlock name="twitter_via"></mt:SetVarBlock>
```

### ソーシャルボタンの表示を設定する
個別ページに表示されるソーシャルボタンの表示・非表示を指定できます。

1. ページ上部のナビゲージョンから ブログ を選択する
1. サイドメニューから [デザイン] - [テンプレート] を選択する
1. [テーマ設定] テンプレートモジュールを編集する
1. 「social_button」から始まる変数のうち、表示したいボタンを `1` にし、表示したくないボタンは `0` にする
1. [変更を保存]ボタンをクリックする
1. 再構築する

```HTML
<mt:Ignore>ソーシャルボタン: 表示する場合は 1 を、表示しない場合は 0 を指定してください。</mt:Ignore>
<mt:SetVarBlock name="social_button_facebook">1</mt:SetVarBlock>
<mt:SetVarBlock name="social_button_twitter">1</mt:SetVarBlock>
<mt:SetVarBlock name="social_button_google">1</mt:SetVarBlock>
<mt:SetVarBlock name="social_button_hatena">1</mt:SetVarBlock>
<mt:SetVarBlock name="social_button_pocket">1</mt:SetVarBlock>
<mt:SetVarBlock name="social_button_line">1</mt:SetVarBlock>
```