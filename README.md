# wine-patches

主にビジュアルノベルゲーをMacにてプレイしやすくするための [Wine](https://www.winehq.org/) のパッチ2つです。
どちらも本家 Wine 12.0-rc1 の時点でまだ直っていません。

| 差分 | 直す場所 | 直すこと |
|---|---|---|
| `0001-win32u-EUDC-font-fallback.diff` | `dlls/win32u/font.c` | ゲームが用意した外字（EUDC）の字が「字がない」表示になる |
| `0002-winegstreamer-seek-NoFlush-deadlock.diff` | `dlls/winegstreamer/quartz_parser.c` | ゲームが `AM_SEEKING_NoFlush` の指定で動画を飛ばすと固まる |

Wine の元ファイルの一番上のフォルダで当てます。

```sh
patch -p1 < 0001-win32u-EUDC-font-fallback.diff
patch -p1 < 0002-winegstreamer-seek-NoFlush-deadlock.diff
```

## 0001：外字（EUDC）

Windows では、字体に無い字を描くときに `HKCU\EUDC\<ANSI のコードページ>` に登録された外字の字体（字体の名前の値か `SystemDefaultEUDCFont`）で補います。

ゲームの中には、❤ などの記号のために自前の外字の字体を持つものがあります。
その場所を `SystemDefaultEUDCFont` に書いて `EnableEUDC` を呼び、私用領域（U+E000〜U+F8FF。Shift_JIS では F040 から）の字を `GetGlyphOutline` や `TextOut` で描きます。
Wine には外字の仕組みが無いので、これらの記号が「字がない」表示になります。

この差分は、足りない字を補う字体の一覧を作るときにその登録を読み、外字の字体のファイルを補う字体の先頭に足します。
読み込んだファイルは覚えておき、登録の場所が変わったときだけ読み直します。

## 0002：AM_SEEKING_NoFlush で飛ばすと固まる

DirectShow の読み取り役（`quartz_parser.c`）の `GST_Seeking_SetPositions` は、流す側の糸が止まっていることを確かめるために、すべての出口の `flushing_cs` を取ります。
流す側の糸は、次へ渡すあいだこの鍵を持ったままです。

一時停止中は、描画役が `Receive()` の中で再生か流し捨てを待ちます。
このときゲームが `AM_SEEKING_NoFlush` の指定で飛ばすと、描画役を流し捨てるものがいません。
流す側の糸は戻らず、飛ばす側の糸は全体の鍵を持ったまま `flushing_cs` を待ち続けるので、ゲーム全体が固まります。

この差分は、止まっていないときは必ず流し捨てます（`AM_SEEKING_NoFlush` を無視します）。
Windows の動きをそのまま写したものではなく、簡単な回避策です。手元では問題なく動いています。

## 試したこと

どちらも Mac（Apple Silicon・Rosetta の上の x86_64 の Wine・新しい WoW64 で 32 ビットのゲーム）で作って試しました。
元にしたのは本家 12.x に近い Wine です。本家 12.0-rc1 にもそのまま当たります。

## ライセンス

Wine を直すものなので、Wine と同じ GNU Lesser General Public License 2.1 以降です。`COPYING.LIB` を見てください。
