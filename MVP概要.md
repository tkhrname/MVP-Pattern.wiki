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

### 各レイヤーの役割

|レイヤー|役割|例|
|:--|:--|:--|
|Model|UIに関係しない純粋なドメインロジックとそのデータを持つ|APIアクセス、DBアクセス、会員ステータスごとの割引率の計算|
|View|操作受付、画面表示|ViewControllerも含む|
|Presenter|ViewとModelの仲介、プレゼンテーションロジックを担う|-|

＊ドメインロジック: 例えば販売管理で請求額の計算、数量と単価からの金額計算など

### Passive View
- Viewを完全に受け身にするパターン
- 各コンポーネントのデータのやりとりはフロー同期
- 全てのユーザーの入力イベントをPresenterに渡す
- PresenterはViewに対して手続き的な描画指示を出す
- ViewはPresenterの指示によってのみ描画処理を行う

#### メリット
- プレゼンテーションロジックのテストがしやすい(Viewは描画処理、Presenterは描画指示)

### Supervising Controller
- フロー同期とオブザーバー同期の両方を使うパターン
- ViewはPresenterとフロー同期、Modelとオブザーバー同期
- 全てのユーザーの入力イベントをPresenterに渡す
- Viewは簡単なプレゼンテーションロジックを持ち、Presenterは複雑なプレゼンテーションロジックをもつ
- ModelはPresenterに呼び出され、Viewに対して描画に必要なデータをイベント通知によって渡す

#### メリット
- Passive ViewではModelが絡むと必ずPresenterを介さないといけない冗長さがあるがSupervising Controllerではない

### 2つのMVPの選定基準
- 全てのプレゼンテーションロジックをテストしたいかどうか
  - Yes: Passive View


