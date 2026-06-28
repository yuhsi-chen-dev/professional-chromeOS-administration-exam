# Module-05_ChromeOS-Tenets_v1.0

# Module 5：ChromeOS Tenets

## Lesson 1：Understand ChromeOS Best Practices

### Admin Best Practices
- 每位管理員使用獨立 Admin 帳號，不可共用。
- 至少建立 2 個 Super Admin。
- 設定 Recovery Options（電話、備援 Email、安全金鑰、Backup Codes）。
- Super Admin 啟用 Advanced Protection。
- 使用 Security Investigation Tool 監控異常。

### Test Domain
- 重大設定（例如 SAML SSO）先在 Test Domain 驗證，再部署正式環境。

### ChromeOS Update
- 建議永遠使用最新 Stable。
- Verified Boot 每次開機自我驗證。
- Rollback 僅限 Emergency。
- Release Channels：
  - Stable（正式）
  - Beta（建議約 5% 裝置）
  - Dev（IT 測試）
  - Canary（開發）

## Lesson 2：Monitoring Fleet
- 啟用 Device Information Reporting。
- 監控 Policy 更新。
- 建立 Activity Rules。
- 監控 Enrollment / Un-enrollment。
- 防止未授權裝置加入。

### Recommended Settings
- Verified Access：Enable
- Forced Re-enrollment：Force
- Enrollment Permissions：限制 OU
- Powerwash：限制一般使用者
- Verified Mode：Require
- 封鎖 chrome://policy、version、net-export、prefs-internals、kill、hang。

## Lesson 3：Hardware Selection
### 選購流程
1. Use Case
2. Specifications
3. Form Factor
4. Device Model

### 重點
- ChromeOS Enterprise Device：內建永久 Enterprise Upgrade。
- ChromeOS Flex：舊 Windows/Mac 轉為 Cloud First Device。
- Works With Chromebook：Google 周邊認證。
- Virtualization：Cameyo、Parallels、Citrix、itopia。

# 考試重點
- Admin 不可共用。
- 至少兩位 Super Admin。
- Test Domain 驗證重大設定。
- Beta 保留約 5% 裝置。
- Rollback 僅 Emergency。
- Verified Boot 每次開機驗證。
- 強制 Forced Re-enrollment。
- Verified Access 啟用。
- ChromeOS Flex = 舊 PC/Mac 安裝 ChromeOS。
- WWCB = 周邊認證。
- 選購流程：Use Case → Specs → Form Factor → Device Model。
