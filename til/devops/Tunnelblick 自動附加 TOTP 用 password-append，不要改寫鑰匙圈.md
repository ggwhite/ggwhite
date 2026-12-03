# Tunnelblick 自動附加 TOTP 用 password-append，不要改寫鑰匙圈

**日期：** 2026-12-03

## 問題

VPN 密碼格式是「固定密碼 + 當下 6 位數 TOTP」。想讓 Tunnelblick 按「連接」就自動帶 OTP，做法是用背景排程每 5 秒跑：

```bash
security add-generic-password -U -s Tunnelblick-Auth-<name> -a password -w "$password$otp"
```

把最新密碼寫進 Tunnelblick 存在鑰匙圈的項目。結果每次連線都跳：

> 「Tunnelblick」想存取鑰匙圈中的密碼「Tunnelblick-Auth-<name>」

按「永遠允許」也沒用，下一次更新後又跳。拒絕或讀不到時，Tunnelblick 還會跳出空白的登入視窗。

## 原因

macOS 鑰匙圈項目除了 ACL 的 applications 清單，還有 `partition_id`（只有分區內的 app 能無提示讀取）。

- Tunnelblick 自己建的項目：`partition_id = teamid:Z2SG5H3HC8`。
- 用 `security add-generic-password -U` 改寫內容後，`partition_id` 被換成 `apple-tool:`，Tunnelblick 不在分區內，每次讀都要使用者授權。
- 「永遠允許」會把 teamid 加回分區，但下一次 `-U` 又整個換掉。
- Tunnelblick 讀不到密碼時，log 寫 `Keychain did not contain VPN password as expected`，並刪掉 defaults 的 `<name>-keychainHasUsernameAndPassword`，所以改跳空白登入視窗。

用 `security dump-keychain -a ~/Library/Keychains/login.keychain-db` 看該項目的 `partition_id` entry 就能驗證。

唯一能在改寫後自動加回分區的方法是 `security set-generic-password-partition-list -S apple-tool:,apple:,teamid:Z2SG5H3HC8 -k <登入密碼>`，必須把 Mac 登入密碼存給 script 用，不值得。

## 解法

不要碰鑰匙圈。鑰匙圈只存固定密碼，讓 Tunnelblick 自己管理。OTP 用 Tunnelblick 內建的 hook 產生：

```bash
#!/bin/bash
# password-append.user.sh：Tunnelblick 每次連線前以使用者身分執行，stdout 會接在已存密碼後面
set -euo pipefail
secret="$(/usr/bin/security find-generic-password -s my-vpn -a totp -w | tr -d ' ')"
left=$(( 30 - $(date +%s) % 30 ))
if (( left < 6 )); then sleep "$left"; fi   # 快過期就等下一組
printf '%s' "$(/opt/homebrew/bin/oathtool --totp -b "$secret")"
```

裝進「已安裝」的設定裡（不是匯入前的 .tblk）：

```bash
sudo install -o root -g wheel -m 755 password-append.user.sh \
  "/Library/Application Support/Tunnelblick/Shared/<name>.tblk/Contents/Resources/"
```

私人設定的路徑是 `/Library/Application Support/Tunnelblick/Users/<user>/<name>.tblk/Contents/Resources/`。

接著在 Tunnelblick 登入視窗輸入帳號和「只有固定密碼」，勾「於鑰匙圈內儲存」。之後按連接就會自動帶 OTP，不跳任何視窗。

## 關鍵洞察

- Tunnelblick 支援一組 `.user.sh` hook：`password-append`、`password-prepend`、`password-replace`、`static-challenge-response`、`dynamic-challenge-response`（`strings /Applications/Tunnelblick.app/Contents/MacOS/Tunnelblick | grep user.sh` 可見）。TOTP 類需求先找這個，不要自己改鑰匙圈。
- 用 `security -U` 改寫別的 app 建的鑰匙圈項目，會把項目「搶」成 `apple-tool:` 分區，原 app 之後讀取都會跳授權視窗。
- 重新匯入 Tunnelblick 設定（例如改密碼後重裝 .ovpn）時，已安裝資料夾會被重建，手動放進去的 hook script 會消失，要再裝一次。
