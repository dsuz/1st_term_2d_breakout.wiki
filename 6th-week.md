# 演出を加えてみよう

## ブロックが壊れた時にパーティクルを再生する
1. ブロックに Particle System を追加する
1. Particle System を設定する
     * Renderer - Material を設定する（Default-Particle でよい）
     * Renderer - Max Particle Size: 0.01
     * Shape - Angle: 1
     * Shape - Radius: 0.3
     * Duration: 1
     * Loopint: Off
     * Start Speed: 50
     * Play On Awake: Off
     * Start Color: 適当
1. Particle を設定した後は、Scene View で再生して Particle の見た目を確認する
1. TargetBlockController スクリプトから Particle を再生する

## ボールに彗星の尾のようなものをつける
1. ボールに Trail Renderer を追加する
1. Trail Renderer を設定する
    * Material: Default-Line
    * Time: 0.5
    * Width: 0.3 からカーブを設定する
    * Color: 適当に透けさせる

## SE をつける
1. ボールと Game Controller のオブジェクトに Audio Source を追加する
1. Audio Clip を設定する。Play On Awake と Loop を Off にすること
1. BallController, GameController スクリプトから Audio Source を再生する

## 動くブロックを作る
MovingObjectController スクリプトを動かしたいブロックに追加し、Inspector から設定する

# 参考
* [Unityのパーティクルでエフェクトを演出](https://qiita.com/yando/items/b6b5c6922b312f1afbd1)
* [UnityのTrailRendererを使って弾の軌跡を表示する](https://gametukurikata.com/mesh/trailrenderer)
