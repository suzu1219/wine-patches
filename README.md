# wine-patches

Small fixes to [Wine](https://www.winehq.org/) found while running Japanese
Windows games on macOS. Both issues are still present in upstream Wine as of
12.0-rc1.

| Patch | Component | Fixes |
|---|---|---|
| `0001-win32u-EUDC-font-fallback.diff` | `dlls/win32u/font.c` | Characters from an application's EUDC font are drawn as missing glyphs |
| `0002-winegstreamer-seek-NoFlush-deadlock.diff` | `dlls/winegstreamer/quartz_parser.c` | Video playback hangs when an application seeks with `AM_SEEKING_NoFlush` |

Apply from the root of a Wine source tree:

```sh
patch -p1 < 0001-win32u-EUDC-font-fallback.diff
patch -p1 < 0002-winegstreamer-seek-NoFlush-deadlock.diff
```

## 0001: EUDC font fallback

On Windows, when a font has no glyph for a character, GDI falls back to the
EUDC (end-user-defined character) font registered under
`HKCU\EUDC\<ANSI codepage>` (a value named after the face, or
`SystemDefaultEUDCFont`).

Some games ship their own EUDC font (for symbols such as a heart).
They write its path to `SystemDefaultEUDCFont`, call `EnableEUDC`, and draw
the symbols from the private use area (U+E000–U+F8FF, Shift_JIS F040 and
up) with `GetGlyphOutline` / `TextOut`. Wine has no EUDC support, so these
symbols come out as missing glyphs.

The patch reads that registry key when a font's linked fallback list is built,
loads the EUDC font file, and adds it as the first linked child font. The
loaded file is cached and is reloaded only when the registered path changes.

## 0002: seek with AM_SEEKING_NoFlush deadlocks

In the DirectShow parser (`quartz_parser.c`), `GST_Seeking_SetPositions` takes
every source pin's `flushing_cs` to make sure the streaming threads are idle.
The streaming thread holds that lock while it delivers a sample downstream.

When the graph is paused, a renderer blocks in `Receive()` until the graph runs
or is flushed. If the application seeks with `AM_SEEKING_NoFlush` at that
moment, nothing flushes the renderer. The streaming thread never returns, and
the seeking thread waits on `flushing_cs` forever, holding the filter graph
lock, so the whole application hangs.

The patch always flushes when the filter is not stopped (it ignores
`AM_SEEKING_NoFlush`). This is a simple workaround rather than an exact model
of Windows behaviour. It has been working for us.

## Testing

Both patches were built and tested on macOS (Apple Silicon, x86_64 Wine under
Rosetta, new WoW64 with 32-bit games). The base was a Wine tree close to
upstream 12.x. They apply cleanly to upstream 12.0-rc1.

## License

These patches modify Wine and are distributed under the same license, the
GNU Lesser General Public License, version 2.1 or later. See `COPYING.LIB`.

---

## 日本語の説明

Mac で日本の Windows ゲームを動かしていて見つけた、Wine の直し2つです。
どちらも本家 Wine 12.0-rc1 でまだ直っていません。

- **0001 外字（EUDC）**：ゲームが自分で用意した外字の字体（❤ などの記号）が、四角にバツなどの「字がない」表示になる。外字の設定にある字体を、足りない字を補う字体の先頭に足して直す。
- **0002 動画が固まる**：ゲームが動画を「NoFlush」の指定で飛ばすと、一時停止中の描画役で待つ糸と飛ばす側が互いに待って固まる。止まっていない間は必ず流し捨てるようにして直す。
