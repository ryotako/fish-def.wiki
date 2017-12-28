[:us:](https://github.com/ryotako/fish-def/blob/master/README.md) :jp:

# fish-def

[![Build Status][travis-badge]][travis-link]
[![Slack Room][slack-badge]][slack-link]
[![fish2.7.0](https://img.shields.io/badge/fish-2.7.0-brightgreen.svg)](https://github.com/fish-shell/fish-shell)

fishの関数・補完の管理をもっと簡単に！

組み込みの`funced`関数との違い:

- 一時ファイルを作らず`*.fish`ファイルを直接編集します．
  - そのため，エディタのundo履歴が活用できます．
- 関数の定義だけでなく，関数が書かれたファイル`*.fish`そのものを削除します．
  - そのため，オートロード関数が削除できます．
- 自作の関数だけを管理します．プラグインマネージャによって導入された関数は無視されます．

## 使い方

```fish
def [options] function-names...
```

### 編集

自作の関数を`def`コマンドで編集します．プラグインによって導入された関数を上書きする場合には`--force(-f)`オプションを用います.
```fish
def foo         # EDITOR環境変数で指定されたエディタで ~/.config/fish/functions/foo.fish を開きます.
def --force def # プラグインによって導入された関数を上書きします．
```

### 削除

`--erase(-e)`オプションで関数定義が書かれたファイルを削除します．`functions --erase`ではオートロード関数を削除できませんでしたが，`def --erase`なら可能です.

```
def --erase foo # foo.fishファイルが削除されます．警告ダイアログはありません．
```

### 列挙

`--list(-l)`オプションで`~/.config/fish/functions`に存在する自作関数の名前を列挙します．ただし，エイリアスは無視されます．

```
def --list
```

### 補完の管理

上記に加えて`--complete(-c)`オプションを加えることで，関数のかわりに補完設定を編集・削除・列挙できます．

```fish
def -c foo         # ~/.config/fish/completionsを編集します
def -c --erase foo # ~/.config/fish/completionsを削除します
def -cl            # 自作の補完設定を列挙します
```

## 設定

もし，関数や補完の管理に`~/.config/fish/functions`や`~/.config/fish/functions`を使わない場合，かわりのディレクトリを指定してください.

```
set -U def_function_path ~/my/function/dir
set -U def_complete_path ~/my/complete/dir
```

現在の関数・補完の置き場所は`--root(-r)`オプションで確認できます．

```
def -r  # ~/my/function/dir
def -cr # ~/my/complete/dir
```

## インストール

[fisherman]を使う場合

```
fisher ryotako/fish-def
```

[travis-link]: https://travis-ci.org/ryotako/fish-def
[travis-badge]: https://img.shields.io/travis/ryotako/fish-def.svg
[slack-link]: https://fisherman-wharf.herokuapp.com
[slack-badge]: https://fisherman-wharf.herokuapp.com/badge.svg
[fisherman]: https://github.com/fisherman/fisherman
