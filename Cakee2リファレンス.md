## LayerManager
各Layerを管理する。アプリケーション内にインスタンスが一つしか存在しないシングルトンを適用している。
* LayerManager*inst() LayerManagerのインスタンスを取得する。
* void mainLoop() Layerの整理整頓、更新、描画処理を行う。
* void addLayer(Layer* you,Layer* layer, StackingMode sm) 指定された位置関係に基づきLayerの追加を行う。
<br>you: 位置関係において比較される側のLayer。主にこのメソッドの呼び出し元がここに代入される。
<br>layer: 新しく追加するLayer。
<br>sm: layerの位置。内容によってはyouと比較されることがある。