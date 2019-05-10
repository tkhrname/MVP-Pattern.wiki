## MVPパターン
### 概要
- 画面の描画処理とプレゼンテーションロジックとを分離するアーキテクチャ
- PresenterがViewに対して手続き的に描画処理を出すフロー同期を導入している
- 必要な箇所はprotocoloとして宣言してコンポーネント間を疎結合にする

### 目的
- テストの容易性
- 作業分担が容易
- 保守しやすさ

### 2つのデータの同期方法
#### フロー同期
- 上位レイヤーを下位レイヤーに都度セットしてデータを同期する**手続き的な**同期方法
- データフローが追いやすい

#### オブザーバー同期
- 監視元である下位レイヤーが監視先である上位レイヤーからObserverパターンを使って送られるイベント通知を受け取ってデータを同期させる**宣言的**な同期方法
- 共通した監視先を持つ複数の箇所でデータを同期しやすい

### MVCとの違い(Supervising Controller)

|役割|MVC|MVP|
|:--|:--|:--|
|画面表示|View|View|
|ユーザー操作受け付け|Controller|View|
|Modelへの処理要求|Controller|Presenter|
|プレゼンテーションロジック|Model|Presenter|
|ドメインロジック|Model|Model|

### 2つのMVP

#### MVP(Supervising Controller)役割

|役割|レイヤー|
|:--|:--|
|画面表示|View|
|ユーザー操作受け付け|View|
|Modelへの処理要求|Presenter|
|プレゼンテーションロジック|Presenter|
|ドメインロジック|Model|

#### MVP(Passive View)役割

|役割|レイヤー|
|:--|:--|
|画面表示|View|
|ユーザー操作受け付けPresenterに伝える|View|
|ViewからのコマンドをModelに送る|Presenter|
|Modelの変更を受け取りViewを更新|Presenter|
|コマンドを受けて自身を更新|Model|






