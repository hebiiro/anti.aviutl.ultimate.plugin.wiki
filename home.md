# アルティメットプラグイン

このプラグインは複数の機能(アドイン)を管理します。<br>

## 設定方法

基本的には`config`フォルダ内のファイルをテキストエディタで編集します。<br>
アドインによってはGUIで設定できる場合もあります。<br>

## アドインの有効/無効化

1. AviUtlを一旦終了します。<br>
2. `ultimate.auf.json`をテキストエディタで編集します。<br>
	* `active`<br>
		* `true`にするとそのアドインが読み込まれます。<br>
		* `false`にするとそのアドインは読み込まれません。<br>
	* `name`<br>
		* アドインの名前です。<br>
	* `args`<br>
		* アドインに与える引数です。<br>
		* 主に開発者用のオプションです。<br>
		* デバッグバージョンで`debug`を与えるとデバッグトレースが有効になりますが、リリースバージョンでは何の影響ありません。<br>
3. AviUtlを起動します。<br>
---
`ultimate.auf.json`の例<br>
```
{
	"addin": [
		{ "active": true, "name": "dark", "args": "debug" },
		{ "active": true, "name": "workspace", "args": "debug" },
		{ "active": true, "name": "filer", "args": "debug" },
		{ "active": true, "name": "audio_graph", "args": "debug" },
		{ "active": true, "name": "item_wave", "args": "debug" },
		{ "active": true, "name": "filter_copy", "args": "debug" },
		{ "active": true, "name": "filter_drag", "args": "debug" },
		{ "active": true, "name": "color_code", "args": "debug" },
		{ "active": true, "name": "last_frame", "args": "debug" },
		{ "active": true, "name": "output_check", "args": "debug" },
		{ "active": true, "name": "image_export", "args": "debug" },
		{ "active": true, "name": "text_split", "args": "debug" },
		{ "active": true, "name": "item_align", "args": "debug" },
		{ "active": true, "name": "font_preview", "args": "debug" },
		{ "active": true, "name": "font_select", "args": "debug" },
		{ "active": true, "name": "scene_select", "args": "debug" },
		{ "active": true, "name": "ease_select", "args": "debug" },
		{ "active": true, "name": "zoom_select", "args": "debug" },
		{ "active": true, "name": "dirty_check", "args": "debug" },
		{ "active": true, "name": "namecage", "args": "debug" },
		{ "active": true, "name": "editbox_tweaker", "args": "debug" },
		{ "active": true, "name": "exedit_tweaker", "args": "debug" },
		{ "active": true, "name": "dialog_position", "args": "debug" },
		{ "active": true, "name": "dialog_size", "args": "debug" }
	]
}
```

## アドインの一覧

詳細は内部名のところのリンク先ページを参照してください。

| 内部名 | 一般名 | 機能 |
|:---|:---|:---|
| [[dark]] | ダークモード化 | AviUtlをダークモード化します。 |
| [[workspace]] | ワークスペース化 | AviUtlをワークスペース化します。 |
| [[filer]] | ファイラ | AviUtl内でエクスプローラを表示します。 |
|---|---|---|
| [[filter_copy]] | フィルタコピー | 設定ダイアログのフィルタをコピペできるようにします。 |
| [[filter_drag]] | フィルタドラッグ | 設定ダイアログのフィルタをドラッグで移動できるようにします。 |
| [[dirty_check]] | 終了確認 | 終了する前にプロジェクトの変更を確認します。 |
| [[output_check]] | 出力確認 | 動画を出力する前に設定を確認します。 |
| [[text_split]] | テキスト分解 | テキストオブジェクトを文字毎に別々のオブジェクトに分解します。 |
| [[item_align]] | アイテム整列 | タイムラインのアイテムを整列します。 |
| [[image_export]] | 画像エクスポート | 現在のフレームまたは選択アイテムを画像としてエクスポートします。 |
| [[scene_select]] | シーン選択 | シーンをボタンで選択できるようにします。 |
| [[easing_select]] | イージング選択 | イージングをGUIで選択できるようにします。 |
| [[zoom_select]] | ズーム選択 | タイムラインのズーム値をボタンで選択できるようにします。 |
| [[font_preview]] | フォントプレビュー | フォントのプレビューを確認しながら選択できるようにします。 |
| [[font_select]] | フォント選択 | カスタムメニューからフォントを選択できるようにします。 |
|---|---|---|
| [[namecage]] | アイテム名常時表示 | アイテム名がタイムラインから出ないようにします。 |
| [[last_frame]] | 最終フレーム自動調整 | 最終フレームを自動的に調整します。 |
| [[color_code]] | カラーコード追加 | 「色の選択」ダイアログにカラーコードを追加します。 |
| [[editbox_tweaker]] | エディットボックス微調整 | エディットボックスの挙動を微調整します。 |
| [[exedit_tweaker]] | 拡張編集微調整 | 拡張編集の挙動を微調整します。 |
| [[dialog_position]] | ダイアログ位置調整 | ダイアログがモニター外に表示されないように調整します。 |
| [[dialog_size]] | ダイアログサイズ調整 | DPIに合わせてダイアログのサイズを調整します。 |
<!--
| [[]] |  |  |
-->
