# SKTestSession 在剛清空的模擬器第一次跑會連到 Sandbox

**日期：** 2026-12-02
<!-- slug: sktestsession-fresh-simulator-binds-sandbox -->

## 問題

用 `SKTestSession(configurationFileNamed:)` 的 StoreKit 單元測試（host 在 app 裡跑），在 `xcrun simctl erase` 之後**第一次**跑一定失敗：`Product.products(for:)` 回空陣列，購買、退款、到期相關測試全倒。第二次以後每次都過。

## 原因

單元測試跑在 host app 的行程裡。app 一啟動就碰 StoreKit（例如 `scenePhase == .active` 時查 `Transaction.currentEntitlements`），這時測試還沒建立 `SKTestSession`，模擬器上也還沒有這個 bundle id 的本機 StoreKit 設定。

那一次呼叫讓整個行程綁定到真的 **Sandbox** 環境。約 1.5 秒後 `SKTestSession` init 才把設定存進模擬器，但同一個行程之後的 `products(with:)` 還是走 Sandbox，storekitd log 會出現 `Ignoring empty product response`（打的是 `amp-api.sandbox.apple.com`）。

設定存下來後會留在模擬器上，所以下一次行程一啟動就綁到本機設定，測試就過了。

## 解法

- 測試裡重試 `loadProducts()` **沒用**：空結果持續整個行程（實測重試 20 次、10 秒都是 0）。
- 在 XCTest 底下讓 app 啟動時不碰 StoreKit：商品能載入，但第一次 `purchase` 還是走 Sandbox，跳出「登入 Apple 帳號」系統對話框，測試卡 60 秒逾時。
- 可行做法：
  - 清空模擬器後先「暖機」跑一次 StoreKit 測試，讓設定存進模擬器，再跑正式那輪。
  - 或把 StoreKit 測試搬到沒有 host app 的 test target（app 啟動碼就不會搶先碰 StoreKit）。

診斷指令：

```bash
xcrun simctl spawn <sim-id> log show --last 5m --predicate 'process == "storekitd"'
```

看 `Running task with context: ([Client] <bundle id> Sandbox)` 出現在 `saveConfigurationData` 之前，就是這個問題。

## 關鍵洞察

StoreKit 的環境（本機設定 vs Sandbox）是**行程第一次碰 StoreKit 時決定的**，不是每次呼叫決定。只要 host app 比 `SKTestSession` 早一步呼叫 StoreKit，那個行程就回不去了；「第一次失敗、之後都過」的 flaky 測試，先懷疑某個狀態被持久化到模擬器上。
