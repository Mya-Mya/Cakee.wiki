## class LayerManager
各Layerを層状に管理する。上に配置されるほどLayer::drawで描画されたものは上に表示される。アプリケーション内にインスタンスが一つしか存在しないシングルトンを適用している。
* LayerManager*inst() LayerManagerのインスタンスを取得する。
* void mainLoop() Layerの整理整頓、更新、描画処理を行う。ゲームエンジン内で一定時間ごとに繰り返し呼び出されることを想定している。
* void addLayer(Layer* you,Layer* layer, StackingMode sm) 指定された位置関係に基づきLayerの追加を行う。
<br>you: 位置関係において比較される側のLayer。主にこのメソッドの呼び出し元がここに代入される。
<br>layer: 新しく追加するLayer。
<br>sm: layerの位置。内容によってはyouと比較されることがある。
* void requireDelete(Layer* you) Layerの除外とインスタンス削除を予約する。
<br>you: 削除するLayer
<br>実際削除されるのはこのメソッドが呼び出された後の初回のmainLoopの呼び出し時であるため、Layerがupdateもしくはdrawメソッド内で自身をyouに指定しこのメソッドを呼び出したとしてもnullptrによる例外は発生しない。
* void requireSwap(Layer * you, Layer * another) Layerの入れ替えを行う。
<br>you: 入れ替える元となる古いLayer
<br>another: 入れ替える後となる新しいLayer
<br>youの位置にanotherを代入し、youを削除する。youの削除方法はrequireDeleteと同じ。

## class Layer
一つの層の画面として機能する。Cakee2によって動作するゲームやアプリケーションのシーンやポップアップは全てこれを継承する。
* void update() その画面内における演算や処理を書く。
* void draw() その画面内における描画を書く。
* bool canUndersUpdate() 自身より下に配置されているLayerのupdateメソッドを呼び出すかどうか。

## enum StackingMode
LayerManager::addLayerにおいて新しく追加するLayerの位置や位置関係を表現する。
* Top 最上
* Above youのすぐ上
* Bottom 底