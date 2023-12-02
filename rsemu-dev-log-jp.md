## 覚え書き

デバッグ用コンソール

```cpp
// コンソールを開く
OpenColsole("title");

// ログ出力
dprint("text");
```

## 変更点

```
231202

一旦 game title init でコンソール開く処理追加。

GameGuardを無効化したいので、プロジェクト設定に `NO_GAMEGUARD` を追加
```