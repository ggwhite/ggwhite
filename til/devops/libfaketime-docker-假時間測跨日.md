# 用 libfaketime 讓 Docker 容器跑假時間，不用等到跨日就能測

**日期：** 2026-12-17
<!-- slug: libfaketime-docker-fake-clock-skynet -->

## 問題

要測「元旦那週會不會被拆成兩週」這種跟日期有關的修正，不可能等到 12-31 再測。
想讓 dev 環境的遊戲容器（skynet + Lua）以為現在是 2026-12-31 23:55，然後跳到 2027-01-01、01-04。

第一次照 libfaketime 預設編法 `LD_PRELOAD` 進去，每個容器一啟動就掛：

```
xmalloc: Out of memory trying to allocate 54 bytes
Aborted (core dumped) .../skynet config_xxx
```

## 原因

1. **預設編譯開了 `-DFAKE_PTHREAD`，跟 skynet 內建的 jemalloc 衝突。**
   jemalloc 拿到 NULL，skynet 自己的 malloc hook 印出 xmalloc OOM。不是記憶體不夠。
   只 preload、完全不設 FAKETIME 也會崩，證明是函式庫本身，不是時間設定。
2. **`FAKETIME="@2026-12-31 23:55:00"` 是「每個行程從自己啟動那刻開始走」。**
   兩個相隔 2 秒的 `date` 都印 23:55:00。服務有幾十個行程陸續啟動，彼此時鐘會差好幾分鐘。

## 解法

編的時候拿掉 `FAKE_PTHREAD`，也要拿掉 `-Werror`（關掉後會有 unused function 警告，`-Werror` 下不產出 `.so`），並指定 target：

```bash
docker run --rm -v /tmp/faketime-build:/out rockylinux:8 bash -c '
dnf -y -q install gcc make git >/dev/null 2>&1
git clone -q --depth 1 --branch v0.9.14 https://github.com/wolfcw/libfaketime /src
cd /src/src && sed -i "s/ -DFAKE_PTHREAD//; s/-Werror //" Makefile
make libfaketime.so.1 && cp libfaketime.so.1 /out/'
```

在跟目標 image 同 glibc 的容器裡編（這裡是 Rocky 8 / glibc 2.28）。

時間改用「時間檔＋相對偏移」，所有行程共用：

```bash
# 偏移 = 目標時間 - 現在
echo "+$(( $(date -d '2026-12-31 23:55:00' +%s) - $(date +%s) ))" > /tmp/faketime-build/faketimerc
```

compose override（不動原本的 compose.yml）：

```yaml
services:
  app:
    volumes:
      - /tmp/faketime-build:/opt/faketime:ro   # 不要掛 /tmp，compose 若有 tmpfs: /tmp 會蓋掉
    environment:
      LD_PRELOAD: /opt/faketime/libfaketime.so.1
      FAKETIME_TIMESTAMP_FILE: /opt/faketime/faketimerc
      FAKETIME_DONT_FAKE_MONOTONIC: "1"
      FAKETIME_CACHE_DURATION: "1"
```

之後要跳時間，改 `faketimerc` 就好，1 秒內生效，不用重啟容器。

快速驗證能不能用：拿要測的 binary 跑一個不存在的 config。程式在讀 config 前就會配置記憶體，崩不崩一跑就知道。

## 關鍵洞察

- **libfaketime 只攔 libc 的 `time()`／`gettimeofday()`／`clock_gettime()`。** Lua、Java 有效；Go 與靜態連結的程式無效。
- **`FAKETIME_DONT_FAKE_MONOTONIC=1` 很重要**：計時器、心跳走真實 monotonic 時鐘，跳時間不會讓 timer 亂飛。
  代價是「開機時讀一次 wall clock、之後靠 monotonic 累加」的時間（例如 skynet 的 `starttime + now`）不會跟著時間檔變，要重啟容器才會套用新偏移。測之前先看程式用的是哪個時間來源。
- **DB 主機不受影響**：MySQL `NOW()`、Redis TTL 都還是真實時間；有 HMAC 時間戳檢查的跨服務呼叫會因為時間差被擋。
- **會留下未來日期的資料**（例如按日期建的 Mongo 庫、預建的分表），只能在 dev 用，測完要清。
- **一定要先用舊版 image 跑一次對照組**，確認測試真的能重現 bug，修正版的 PASS 才有意義。
