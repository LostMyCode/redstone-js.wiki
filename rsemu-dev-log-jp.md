## 覚え書き

デバッグ用コンソール

```cpp
// コンソールを開く
OpenColsole("title");

// ログ出力
dprint("text");
```

韓国語の文字化けでビルドが通らない

```
1. 設定で「地域と言語」を開いて形式を「英語」or「韓国語」にする
2. システムロケールを「韓国語」に変更する
```

特殊ケース: Error spawning cl.exe でビルドできない

```
原因はisoでインストールする前に変な方法で入れた VC++6.0 を起動していてInclude系ディレクトリが勝手にセットされていたためだった。
Tools -> OPtions -> Directories で Executable Files などを インストールし直した場所にセットしてやるとビルドが開始されるようになった。
```

## 変更点

```
231202

一旦 game title init でコンソール開く処理追加。

GameGuardを無効化したいので、プロジェクト設定に `NO_GAMEGUARD` を追加
```