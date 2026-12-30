# DNS_Filter_List

給使用 AdGuard 類 DNS 過濾服務的人：可直接訂閱的個人規則清單，主要用來放行被其他封鎖清單誤擋的網域。

## 使用方式

在 DNS 過濾服務的自訂清單中，加入需要的檔案網址。例如放行 Netflix：

```text
https://raw.githubusercontent.com/JW-Albert/DNS_Filter_List/main/Allowed/media.txt
```

要停用時，移除該訂閱即可。

## 清單

| 檔案 | 內容 |
|---|---|
| `Allowed/airline.txt` | 航空公司 |
| `Allowed/apple.txt` | Apple 與 iCloud |
| `Allowed/bank.txt` | 銀行 |
| `Allowed/educate.txt` | 線上教育 |
| `Allowed/financial.txt` | 金融服務 |
| `Allowed/gov.txt` | `gov.tw` 與其子網域 |
| `Allowed/IG_reels.txt` | Instagram 與其使用的 CDN |
| `Allowed/media.txt` | Netflix |
| `Allowed/tech.txt` | NVIDIA 與 Cloudflare |
| `Blocked/` | 個人用的封鎖規則 |
| `filter_1.txt` | 部分 `Allowed/` 規則的合併檔 |

## 規則格式

規則使用 AdGuard 語法：

| 寫法 | 作用 |
|---|---|
| `@@\|\|example.com^` | 放行網域與其子網域 |
| `@@\|\|example.com^$important` | 放行，並優先於一般封鎖規則 |
| `\|\|example.com^$dnsrewrite=target` | 把查詢改寫到指定目標 |

## 限制

- `filter_1.txt` 需要手動更新，目前不包含銀行、教育、金融與 Instagram 規則。需要完整內容時，請分別訂閱各檔案。
- `IG_reels.txt` 會放行整個 `fbcdn.net`，不只影響 Instagram。
- `Blocked/` 依賴作者自己的網域，不建議他人訂閱。
- 規則沒有自動測試，實際效果尚未驗證。
