### Presenter
#### Inputのプロトコル
- Viewからのコマンドを受け取りModelを実行するFunction
- Modelから受け取ったデータでViewの表示に使うデータ
- 意味: Viewからのインプット

#### Outputプロトコル
- PresenterからViewへの描画更新処理
- ViewControllerで実装する

#### Presenterクラス
- Inputを実装
- OutPutとModelで初期化する
- Inputの実装内でModelを実行し、結果の処理としてOutputを利用する

### ViewController
- 初期化処理(Injectという名前で)presenterを渡す

Viewは完全に受け身になる。
実際のViewがなくてもPresenterのテストができる。