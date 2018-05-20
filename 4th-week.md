### GOAL
1. ブロックを崩すと得点が入るようにする
1. ボールが落ちたらゲームオーバーになり、リスタートできるようにする
1. (おまけ)ボールがぶつかる度に少しずつ動きを速くする
1. (おまけ)ボールが水平移動してゲーム進行が不可能にならないようにする

### STEPS
1. ブロックを崩すと得点が入るようにする
    1. TargetBlockController に「ブロックを破壊した時に入る点数」を設定する public 変数を追加する
    1. BallController に「スコアを保存する変数」を追加する
    1. BallController に「ターゲットブロックに衝突した時にスコアを加算する処理」を追加する
    1. ゲームシーンに「スコアを表示する Text」を追加する
    1. BallController に「点数が追加される度に表示を更新する処理」を追加する
1. ゲームオーバーとリスタートを制御する
    1. BallController を修正して「ゲームを開始/リセットする」public 関数を追加する
    1. ゲームを管理するための GameController を追加する。今回は「ミス」「ゲームオーバー」「キーボード入力したらスタート/リスタート」を制御する
    1. ゲームスタートやゲームオーバーを表示するための Text をシーンに追加する
    1. GameController をシーンに追加する

### STRETCH GOAL
1. リスタート時にはブロックを並べ直す
1. ブロックが全て壊れたらゲームクリアとする

### REFERENCE
#### GetComponent
* [スクリプト リファレンス](https://docs.unity3d.com/ja/current/ScriptReference/GameObject.GetComponent.html)
* [UnityでGetComponentを使って"参照"を得るということ。](http://unity-indie-dou.hatenablog.com/entry/2017/08/19/100000)
#### UnityEngine.UI.Text
* [UnityのuGUIでの文字の出し方](https://qiita.com/JunShimura/items/864054bb9710b63c1a3b)
* [Textコンポーネントを徹底解説](http://tech.pjin.jp/blog/2017/01/19/unity_ugui_text/)
* [ScriptからuGUIのTextにアクセスして内容を変更する](https://qiita.com/cotsdrop/items/c5924842aac4ca6e8d54)
