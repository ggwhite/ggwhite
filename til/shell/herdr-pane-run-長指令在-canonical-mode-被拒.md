# herdr pane run 長指令在 canonical mode 被拒

**日期：** 2026-11-26
<!-- slug: herdr-pane-run-1024-byte-canonical-limit -->

## 問題

loupe 的全螢幕檢視器（`f`／`/loupe`）一打開就馬上關掉。單張圖測試都正常，session 裡圖片累積到十幾張後才會發生。

## 原因

`openFullscreen` 依序做 `herdr pane split` → `pane zoom` → `pane run <pane> <line>`，`<line>` 把 session 裡每張圖的路徑全部塞進同一行。新 pane 的 shell 還沒跑到 prompt 時，tty 仍在 canonical mode（行緩衝），單行上限 1024 bytes。herdr（0.9.5）因此直接拒絕：

```
{"code":"pane_send_failed","message":"input contains a 2482-byte line but the terminal is in canonical mode with a 1024-byte limit; wait for the shell prompt and retry"}
```

`run()` 回 false，程式照失敗路徑把剛開的 pane 關掉，看起來就是「一閃就跳出去」。

證據在 `~/.config/herdr/herdr-server.log`：45 ms 內出現 `pane.split ok → pane.zoom ok → pane.send_input outcome="error" → pane.close`。

## 解法

把完整指令寫進腳本檔，`pane run` 只送一行短指令：

```ts
await $.fs.write(script, `exec ${line}\n`)
await run($, ['herdr', 'pane', 'run', pane, `sh ${shellQuote(script)}`])
```

腳本名稱依 pane id 命名，避免兩個檢視器互相覆蓋。

## 關鍵洞察

- 送進 pane 的長度跟「資料量」成正比時（路徑清單、參數列表），遲早撞到 tty 的 1024-byte canonical 上限；一律改傳檔案路徑。
- 單元測試只用 1 張圖會漏掉這類問題；要加「大量長路徑」的測試，並斷言送出的那行 < 1024 bytes。
- 外部工具的行為先查它自己的 server log，比在 pty 裡重現快。
