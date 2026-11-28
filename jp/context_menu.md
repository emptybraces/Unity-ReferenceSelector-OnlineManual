## カスタムコンテキストメニュー
---
参照フィールド上で右クリックすることで、Reference Selector のカスタムメニューを呼び出すことができます。<br>
通常の参照フィールドだけでなく、配列・リストフィールドにも対応しています。

![img](../images/context_menu1.png)

## Suggestions
---
右クリックしたフィールドの変数名に似た名前のオブジェクトを、選択履歴の中から探し、近い順に最大10件表示します。<br>
例えば `weaponSocket` なら **WeaponSocket**、`muzzlePoint` なら **Muzzle**、`patrolPoints` なら **Point_01** が候補になります。<br>
`m_` や `_` などの接頭辞は無視され、配列の要素では配列の変数名が使われます。<br>
参照フィールドに割り当て可能なオブジェクトのみが表示され、候補がない場合はグレーアウトします。

![img](../images/context_menu_suggestions.png)

## Selection History 
---
選択履歴の中から、任意のオブジェクトを参照として設定できます。<br>
参照フィールドに割り当て可能な型を持つオブジェクトのみが表示されます。<br>
型の異なるコンポーネントも、付いているGameObject経由で設定できます（例: Camera を Transform フィールドへ）。

![img](../images/context_menu2.jpg)

## Hierarchy Tree
---
親・子・同一階層のオブジェクトを対象に、参照フィールドと同一の型を持つオブジェクトを検索して割り当てます。<br>
複数オブジェクトを選択している場合は、それぞれのオブジェクトごとに個別処理が行われます。<br>
アクティブオブジェクト以外についても、それぞれの階層位置を基準に検索が行われます。<br>
対応するオブジェクトが見つからない場合は、null が設定されます。

![img](../images/context_menu3.jpg)

## Copy from Sibling / Copy to Sibling
---
同じ親を持つ兄弟オブジェクトを Hierarchy の上方向・下方向にたどり、同じコンポーネントが付いた最初のオブジェクトとの間でフィールドの値をコピーします。間にあるコンポーネントを持たないオブジェクトは飛ばします。<br>
例: A、B（コンポーネントなし）、C の順に並んでいて A を選択している場合、`Below` の対象は C です。

- `Copy from Sibling`: 兄弟オブジェクトの値を、選択中のオブジェクトへコピーします。
- `Copy to Sibling`: 選択中のオブジェクトの値を、兄弟オブジェクトへコピーします。
- `Above` / `Below`: 選択中のオブジェクトより上 / 下を探します。メニューには見つかったオブジェクトの名前が表示されます。
- `(whole array)`: 要素ひとつではなく、配列・リスト全体をコピーします。

複数選択時には、各オブジェクトごとに個別処理が行われます。

![img](../images/context_menu_sibling.png)

## Get Component
---
GetComponent系APIと同等の処理を、エディタ上で直接実行できます。<br>
配列フィールドにも対応しており、複数選択時には各オブジェクトごとに個別処理が行われます。

![img](../images/context_menu5.png)

## Recently Selected
---
Selection History の中から、最も直近で割り当て可能な参照オブジェクトを自動的に設定します。

## Last Assigned
---
Reference Selector のメニュー操作によって、最後に割り当てられた参照オブジェクトを再設定します。

