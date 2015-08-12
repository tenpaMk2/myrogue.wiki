# アルゴリズムの概要

極簡単に流れだけ乗せておく。

1. 次のターンの（ゲーム内での）時間がくる。
2. `TurnManager`が`TurnQueueEntry`の`start_turn()`メソッドを呼び出す
3. `TurnQueueEntry`が`Character`の行動を開始する。
  1. `Character`が`Hero`（プレーヤー）なら、
    1. 現在の画面が`viewer`によって描画される。
    2. `Controller`がユーザの入力待ちを開始する。
    3. `Hero`がユーザの入力に沿って行動する。
  2. `Character`が`NPC`なら、
    1. `AI`によって行動が決定される。
    2. `NPC`が`AI`に決定された行動をする。
4. 行動を終了した`Character`は`TurnManager`に`TurnQueueEntry`を登録する。
5. 1の繰り返し。

このrogueでは`TurnManager`がゲームの時間的な流れを管理する。
`TurnManager`は（ゲーム内での）特定の時間が来たら`TurnQueueEntry`をポップし、
対応する`Character`の行動を開始する。

開始する行動は、`Character`が`Hero`か`NPC`かで分かれる。
`Hero`のターンが来たら、`Controller`がユーザの入力を開始する。
`NPC`のターンが来たら、`AI`が`NPC`の行動を決定する。
どちらの場合も、行動が終了したら、`TurnQueueEntry`を`TurnManager`に登録する。

