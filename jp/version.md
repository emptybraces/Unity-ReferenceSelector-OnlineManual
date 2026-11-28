# バージョン
---
## 2.2.1
- [Context Menu] [Bugfix] 複数選択して `Copy from Sibling` / `Copy to Sibling` を使うと、メニューに表示された兄弟ではなく、選択中の別のオブジェクトとの間でコピーされることがある不具合を修正。
- [Context Menu] [Bugfix] `Copy to Sibling` で、コピー先に対象のフィールド（リストの要素など）がない兄弟を飛ばさず、メニューに表示された兄弟とは別のオブジェクトへコピーしようとする不具合を修正。

## 2.2.0 (2026-11-28)
- [Context Menu] `Suggestions` メニューを追加。右クリックした変数名に似た名前のオブジェクトを選択履歴から探し、近い順に表示します（例: weaponSocket → WeaponSocket）。
- [Context Menu] `Nearest Sibling` メニューを `Copy from Sibling` / `Copy to Sibling` に名称変更。項目名も Prev/Next から Above/Below に変更し、コピーの向きと対象が分かりやすくなりました。
- [Context Menu] 型の合わないコンポーネントでも、付いているGameObject経由で参照を設定できるように改善（例: Camera を Transform フィールドへ）。
- [Context Menu] [Bugfix] シーンのルート以外にあるオブジェクトで Hierarchy Tree を使うと、別のオブジェクトが設定される不具合を修正。
- [Preferences] フォルダを開いた際の選択復元を、インスペクタを一時的にロックする方式に変更。

## 2.1.0 (2026-03-16)
- [Selection History] 参照を設定したオブジェクトを自動的に選択履歴へ追加する機能を追加。直接選択をしていない参照への再アクセスが可能になりました。
- [Preferences] フォルダを開いた際に、直前の選択オブジェクトを自動で復元するオプションを追加。フォルダ表示によってインスペクタ表示が切り替わってしまうストレスを軽減します。
- [Preferences] EditorPrefsに保存していたパラメータをScritpableObject管理に変更。
- [Preferences] Preferencesに表示していなかったオプションを表示するように修正。

## 2.0.0 (2026-01-31)
- リファクタリングを行い、パフォーマンスが僅かに向上。
- 各ドキュメント、ロゴイメージを刷新。
- [Context Menu] GetComponent操作のメニューを追加。
- [Context Menu] Sibling操作のメニューを追加。
- [Context Menu] 複数編集時にHierarhy Treeメニューを実行した時、選択オブジェクトそれぞれのヒエラルキーツリーから参照を検索するように修正。
- [Inspector Menu] Prev/Next操作のデフォルトショートカットキーをShift+ホイールダウン/アップに修正。
- [Inspector Menu] Open Historyの外観を修正。
- [Inspector Menu] Open Historyで項目選択時、コントロールキーを押しながらクリックするとPropertiesエディタウィンドウを開くオプションを追加。
- [Inspector Menu] 右端のコンフィグボタンのメニューに、"Edit Preferences", "Editor Shortcuts", "Version"を追加
- [Preferences] Reference Selector専用の項目を新規作成
- [Preferences] 選択履歴最大数を追加。

## 1.0.2 (2025-06-26)
- [Bugfix] 特定のジェネリッククラスのフィールドのコンテキストメニュー表示時に例外が発生する。

## 1.0.1 (2025-06-12)
- [Bugfix] 特定の状況でUnityEngine以降の名前空間を持つコンポーネントが取得できない。

## 1.0.0 (2025-02-13)
- 初回リリース