# Lithium 0.26.0.2 繁中／全語系本地化與 lithiumpatch 相容修正

> 上游：`Lithium_0.26.0.2_111_a558be.apk`（8,172,574 bytes，
> SHA-256 `a558be3e3321485838b148bf92b32716cbdb78dc0879f27940c156fe5ca745d1`，
> package `com.faultexception.reader`，versionName `0.26.0.2`，versionCode `111`，
> minSdk 16、targetSdk 36、compileSdk 36，上游簽章 `CN=FE`，
> 憑證 SHA-256 `45 8E 69 35 52 3B 44 DA 98 9D 36 FF DF 88 E0 96 C1 03 65 BA A4 47 5E F1 A4 EF E7 7E 62 44 3B 2B`）。
> 本倉庫已更新為 **0.26.0.2（build 111）** 的 lithiumpatch 相容補丁與 9 語系翻譯。

## 目前狀態

- `lithiumpatch-0.26.0.2-compat.patch` 可乾淨套用到 `pgaskin/lithiumpatch` HEAD `c31bd53a70eed064fdd837aa1cba1e9635d5bc95`，
  在 0.26.0.2 上 **31/31 個補丁全部成功**，並完成 apktool 重編譯、zipalign、簽名。
- 9 語系（zh-rTW、zh-rHK、zh-rCN、de、es、pl、pt-rBR、ru、tr）翻譯已合併完成：
  各語系 `472` 條 strings + `8` 條 plurals + `2` 條 arrays = **482** 條；
  `audit.py` 結果 **ERROR 0 件、WARN 21 件**。
- **已建立 GitHub Release `v0.26.0.2-build111`**，資產：
  `Lithium-Pro-v0.26.0.2_build_111-zhTW-lithiumpatch-resigned.apk`
  （28,316,830 bytes，MD5 `1ab73552ad1bf8c04f9db2f34fe762c8`，
  SHA-256 `1f64cc0680e7f23a4303e79d539f0358cb8e97cc6a93d0edeab0b3001c19fc7d`）。
- 簽章說明：上一版 build 107 的 l10n 私鑰（憑證 SHA-256
  `8D:D7:29:E1:42:CA:12:E1:61:50:82:70:8B:0B:C1:86:38:2B:8E:3D:B9:5C:8B:30:49:2B:4F:C2:0A:87:50:ED`）不在目前環境，
  無法用同一把私鑰重簽；本版改用新產生的本機 `lithium-l10n` 金鑰
  （alias `lithium-l10n`，憑證 SHA-256
  `5D:DA:FA:0F:50:DD:59:37:36:E5:84:0B:62:80:19:59:F3:E2:6A:A5:94:5D:6A:8F:38:29:CE:7F:2B:DE:0D:5D`）。
  金鑰與密碼檔保存在 xiaoxin 的 `/root/.android/lithium-l10n.keystore`、
  `/root/.android/KEYSTORE-PASS.local`、`/root/.android/KEYSTORE-KEY-PASS.local`（皆不進倉）。
  已安裝 CorePatch／簽名繞過的手機可直接安裝；未繞過的手機需先備份、卸載舊版再安裝。

## 這個倉庫放了什麼

| 進倉 | 內容 |
|---|---|
| `README.md` | 本檔 |
| `merge-l10n.py` `audit.py` `localize-patch-strings.py` | 合併／審計／補丁字串資源化三個工具（已改為 0.26.0.2 路徑） |
| `translations-0.26.0.2.json` | 本輪新寫與改寫的譯文表（9 語系，含 0.26.0.2 新增的 7 條上游字串與新增的 2 條 patch contentDescription） |
| `values-default/` + 9 個 `values-<語系>/` | 最終成品資源檔（各 `strings.xml`、`plurals.xml`、`arrays.xml`；各語系 482 條／default 485） |
| `app_strings.tsv` `other-locales-fill.tsv` | 英文原文＋原簡中對照表（350 條，含 0.26.0.2 新增 7 條）、其他 6 語系補齊來源表 |
| `lith-glossary.md` | 術語表與硬規則 |
| `lithiumpatch-0.26.0.2-compat.patch` | lithiumpatch 相容 0.26.0.2 的完整改動（12 檔，12 files changed, 389 insertions(+), 103 deletions(-)） |
| `lithiumpatch-cmd-patchdir.go.txt` `lithiumpatch-cmd-scanline.py.txt` | 先前自寫的 lithiumpatch 輔助工具原始碼 |
| `patch-strings.json` | lithiumpatch 硬編碼字串清單（19 條；`audit.py` 判定 app 字串要用） |
| `logs/` | 實測證據：0.26.0.2 的 `audit-report-0.26.0.2.txt`、`localize-patch-strings-0.26.0.2.log`、`merge-report-0.26.0.2.log`、`merge-write-0.26.0.2.log`、`lithiumpatch-run-0.26.0.2.log`（31 補丁全程）、`apktool-app-patched-0.26.0.2.log`、`patch-diff-0.26.0.2.diff`、`verify-patched-defaultkey-0.26.0.2.log`、`verify-l10n-release-0.26.0.2.log`、`zipalign-release-0.26.0.2.log`，以及上一版 0.25.2 的歷史日誌 |
| **不進倉** | `build-0.26.0.2/`（可重現的中間解包樹與 `app-patched/res` 等）、`KEYSTORE-PASS.local`、上游與產出 APK |

## lithiumpatch 與 0.26.0.2 的相容性

上游 `lithiumpatch` 固定在 `c31bd53`，本補丁修改 12 個檔案：

- `patches/patchdef/patch.go`
  - 新增 smali 正規化比對：`normalizeSmali()` 會移除所有 `.line NN` 除錯行，
    保留原始位移映射，`MustContainSmali`、`ReplaceStringSmali`、
    `ReplaceStringPrependSmali`、`ReplaceStringAppendSmali` 都改用它；
    **只放寬比對、不放寬取代內容**，找不到仍然明確報錯。
  - 保留/提供 `MustContainRe`、`ReplaceStringRePrepend`、`PatchInnerClass`
    等動態定位匿名內部類別與合成取用器的 helper。
- `patches/coversize.go`、`patches/seriesmeta.go`
  - 0.26.0.2 的 `res/layout/books_grid_item.xml` 巢狀深度改變（8 空格 → 12 空格／
    12 空格 → 16 空格），更新對應縮排與比對字串。
- `patches/disableanimation.go`
  - 0.26.0.2 的 `OverScrollView.doOverScroll(I)V` 暫存器配置改變：
    `v2` 是 `OverScrollView$2` listener、`v1` 是 `ValueAnimator`，
    `v0` 在 `addListener` 之後仍被 `iput-boolean` 使用，因此插入的程式碼改用 `v1`，不覆蓋 `v0`。
- `patches/invertcontent.go`、`patches/hyphenation.go`、`patches/fullbleed.go`、
  `patches/moretoolbaractions.go`、`patches/extrathemes.go`、`patches/pseudomat3.go`、
  `patches/seriesdrawer.go`、`main.go`
  - 沿用前一版「以 regex／捕獲群追蹤寄存器與類別編號」的容錯改動；`main.go`
    的 apksigner 參數維持 `--min-sdk-version 21 --max-sdk-version 10000` 與 v1+v2+v3 簽章。

清理重建流程（與上一版相同）：
`0.26.0.2 上游 APK` →（lithiumpatch 31 補丁，輸出 `Lithium-patched-0.26.0.2.apk`）
→ `apktool d` 得到 `app-patched/res` → `localize-patch-strings.py`
→ `merge-l10n.py --write` → `audit.py` → `apktool b` → `zipalign` → `apksigner`。

## 翻譯合併與差異

- 上游 0.26.0.2 與 0.25.2 的預設英文字串差異：
  - 新增 7 條：`categories_edit`、`pick_color_cancel`、`pick_color_ok`、`pick_color_rgb`、
    `pick_color_rgba`、`pick_color_sample_text`、`pick_color_title`；
  - 移除 2 條：`theme_color_dialog_ok`、`theme_color_dialog_title`；
  - 變更 1 條：`page_number_label`（上游改為 `%1$d/%2$d`，lithiumpatch 的 percentage 補丁仍改回
    `%3$d%% chapter  |  %1$d/%2$d %4$d%%`）；
  - plurals 8 組不變；arrays 上游 4 組，lithiumpatch 新增 `dict_names` 技術陣列。
- lithiumpatch 寫死在 XML 的英文介面字串共 **19 條**已轉成 `@string` 資源
  （0.26.0.2 比前一版多出 `display_settings_content_invert_images` 與
  `display_settings_content_invert_page` 兩個 contentDescription）：
  `localize-patch-strings.py` 新增 19 個 key 並改寫 `res/xml/preferences.xml`、
  `res/layout/fragment_display_settings.xml`、`res/menu/reader.xml`、
  `res/layout/empty_series.xml`、`res/layout/series_list_header.xml` 的引用。
- 合併來源優先序（`merge-l10n.py`）：
  1. `translations-0.26.0.2.json` 的 override；
  2. 上一版 0.25.2 成品（`prev-107/res`）——只在英文原文未變時沿用；
  3. 上游 0.26.0.2 該語系自帶的翻譯（`upstream-res/res`）；
  4. 以上皆無 → 報缺漏並失敗。
- `audit.py`：
  ```
  == 各語系條數（strings+plurals+arrays 的 key 數）==
    zh-rTW    472 + 8 + 2 = 482
    zh-rHK    472 + 8 + 2 = 482
    zh-rCN    472 + 8 + 2 = 482
    de        472 + 8 + 2 = 482
    es        472 + 8 + 2 = 482
    pl        472 + 8 + 2 = 482
    pt-rBR    472 + 8 + 2 = 482
    ru        472 + 8 + 2 = 482
    tr        472 + 8 + 2 = 482
    default   472 + 8 + 5 = 485  （其中 3 個陣列是 entryValues，屬技術值刻意不進 locale 檔）

  ERROR 0 件、WARN 21 件
  ```
  WARN 21 條全部是上一版即存在的「短文案偏長」與「原文引號內有空白」人工判斷項。
- `NO_TRANSLATE_ARRAYS` 仍為 `dict_names`、`pref_screen_rotation_values`、
  `pref_volume_pagination_values`。

## 驗證輸出（實測產物）

```
$ python3 merge-l10n.py --report
語系        條數  沿用舊譯  本輪新寫  取上游
zh-rTW      482       449        33       0
zh-rHK      482       449        33       0
zh-rCN      482       449        33       0
de          482       455        27       0
es          482       454        28       0
pl          482       451        31       0
pt-rBR      482       454        28       0
ru          482       455        27       0
tr          482       455        27       0

上游/patch 已移除的 strings（自動跟著刪）：['theme_color_dialog_ok', 'theme_color_dialog_title']

無缺漏。
```
- 清潔重建的 lithiumpatch 執行結果：`31/31` 個補丁成功，產出
  `/work/Lithium-patched-0.26.0.2.apk`（28,276,692 bytes，驗證用 `default.jks`）。
- 驗證用 APK（**不是** l10n 最終簽章）：
  ```
  $ apksigner verify -v --min-sdk-version 21 <apk>
  Verifies
  Verified using v1 scheme (JAR signing): true
  Verified using v2 scheme (APK Signature Scheme v2): true
  Verified using v3 scheme (APK Signature Scheme v3): true
  Verification successful (zipalign -c 4)
  ```
  完整輸出見 `logs/verify-patched-defaultkey-0.26.0.2.log`。
- 以本倉庫的 9 語系資源實際重新編譯的驗證 APK（`Lithium-l10n-test-0.26.0.2.apk`，
  28,312,732 bytes，SHA-256 `4252c9a368947bf6856aebd5774f615004a72a653a5e20b05a7bf7341f1ee92a`，
  同樣以 `default.jks` 簽名）：
  ```
  $ apksigner verify -v --min-sdk-version 21 <apk>
  Verifies
  Verified using v1 scheme (JAR signing): true
  Verified using v2 scheme (APK Signature Scheme v2): true
  Verified using v3 scheme (APK Signature Scheme v3): true
  $ zipalign -c 4 <apk>
  Verification successful
  ```
  androguard 讀取編譯後 `resources.arsc`：package `com.faultexception.reader`、
  versionName `0.26.0.2`、versionCode `111`、minSdk 26、targetSdk 36；
  9 個語系（zh-rTW／zh-rHK／zh-rCN／de／es／pl／pt-rBR／ru／tr）各 472 條 string，
  例如 zh-rTW：`categories_edit=編輯`、`pick_color_ok=確定`、`pick_color_title=選擇顏色`、
  `display_settings_content_invert_images=圖片`、`display_settings_content_invert_page=頁面`、
  `pref_no_page_animation_title=停用翻頁動畫`、`series_title=系列`。
  日誌見 `logs/build-l10n-test-0.26.0.2.log`、
  `logs/verify-l10n-test-defaultkey-0.26.0.2.log`。
- 最終交付 APK（Release `v0.26.0.2-build111` 的資產，以新的 l10n 金鑰重簽）：
  ```
  $ apksigner verify -v --min-sdk-version 21 Lithium-Pro-v0.26.0.2_build_111-zhTW-lithiumpatch-resigned.apk
  Verifies
  Verified using v1 scheme (JAR signing): true
  Verified using v2 scheme (APK Signature Scheme v2): true
  Verified using v3 scheme (APK Signature Scheme v3): true
  Verified using v4 scheme (APK Signature Scheme v4): false
  Number of signers: 1
  $ zipalign -c 4 <apk>
  Verification successful
  ```
  androguard 讀取：package `com.faultexception.reader`、versionName `0.26.0.2`、
  versionCode `111`、minSdk `26`、targetSdk `36`、1 個 signer，
  憑證 SHA-256 `5ddafa0f50dd593736e5840b62801959f3e26aa5945d6a8f3829ce7f2bde0d5d`；
  9 個語系各 472 條 string。日誌見 `logs/verify-l10n-release-0.26.0.2.log`、
  `logs/zipalign-release-0.26.0.2.log`。

## 重跑步驟

```sh
# 0) 準備 build-0.26.0.2/：
#    app-patched/res  = apktool d 0.26.0.2 上游 APK 後套用 lithiumpatch 的完整解包樹
#    upstream-res/res  = 未打補丁的 0.26.0.2 上游資源（apktool d -s）
#    prev-107/res       = 上一版 0.25.2 build 107 的 values-default 與 values-<語系>

# 1) 把補丁寫死的英文轉成 @string
python3 localize-patch-strings.py

# 2) 合併全語系（先檢查，再寫入）
python3 merge-l10n.py --report
python3 merge-l10n.py --write

# 3) 審計：ERROR 必須 0
python3 audit.py build-0.26.0.2/app-patched/res

# 4) 重建（需在含 apktool/zipalign/apksigner 與 l10n keystore 的環境）
#    cd build-0.26.0.2 && apktool b -o unaligned-111.apk app-patched
#    zipalign -f 4 unaligned-111.apk aligned-111.apk
#    apksigner sign --ks ~/.android/lithium-l10n.keystore --ks-key-alias lithium-l10n \
#      --ks-pass pass:"$LITH_KS_PASS" --key-pass pass:"$LITH_KS_PASS" \
#      --min-sdk-version 21 --max-sdk-version 10000 \
#      --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true \
#      --out Lithium-Pro-v0.26.0.2_build_111-zhTW-lithiumpatch-resigned.apk aligned-111.apk
```
`localize-patch-strings.py` 與 `merge-l10n.py` 預設讀取倉庫目錄下的 `build-0.26.0.2/`
（可用環境變數 `LITHIUM_BUILD_DIR` 覆寫）。

---

# 歷史：第 3 版（0.25.2 / build 107，已完成當年版）

- 上游 `0.25.1(106)` + `pgaskin/lithiumpatch` + 全語系翻譯，版本號 0.25.2 / versionCode 107，
  以 `lithium-l10n.keystore` 重簽（v1+v2+v3），憑證 SHA-256
  `8D:D7:29:E1:42:CA:12:E1:61:50:82:70:8B:0B:C1:86:38:2B:8E:3D:B9:5C:8B:30:49:2B:4F:C2:0A:87:50:ED`。
- Release：`v0.25.2-build107`，資產 `Lithium-Pro-v0.25.2_build_107-zhTW-lithiumpatch-resigned.apk`
  （28,291,261 bytes，MD5 `0445ce889ac87bce9c26acf61d5cf533`，
  SHA-256 `a108839e8594d1fc641fa1ccf68ac6093c7f1b58dd2b550e49d46b3694649d67`）。
- 舊版相容補丁檔名 `lithiumpatch-0.25.1-compat.patch` 與舊譯文表
  `translations-0.25.2.json` 已由本輪 0.26.0.2 的檔案取代（可由 git 歷史取得）。

# 歷史：第 2 版（2026-10-22，0.25.0 / build 102）

## 成品
- APK：`~/Downloads/Lithium-Pro-v0.25.0_build_102-zhTW補齊-重簽名.apk`
  - 大小 7,976,644 bytes，MD5 `5f3aa9f3e8a61d0edef6a16a878f906f`（已用 kdeconnect 寄到 RMX3366）
  - 封裝：v1 + v2 + v3 簽章皆通過驗證
  - 簽章者：`CN=Lithium l10n (local rebuild), OU=home, O=avatar, C=TW`
  - 金鑰：`~/.android/lithium-l10n.keystore`，alias `lithium-l10n`（密碼同第 3 版，見上方「金鑰」說明，不入倉）
    （之後要再補翻，務必用同一把金鑰重簽，否則每次都要先資料清空重安裝）
- 翻譯原始檔（可直接編輯後重組）：`~/Downloads/lithium-l10n/`
  - `values-zh-rTW/` `values-zh-rHK/` `values-zh-rCN/` 各含 `strings.xml`、`plurals.xml`、`arrays.xml`
    （第 3 版已把這 9 個 `values-*` 目錄同步成 0.25.2 的最新成品）
  - `app_strings.tsv`＝343 條 app 字串的「英文原文＋原簡中譯文」對照表
  - `lith-glossary.md`＝術語與硬規則（下次改稿照著它就不會跑偏）


## 改了什麼
| 語系 | 改前 | 改後 |
|---|---|---|
| zh-rTW 台灣繁中 | 105 條（全是 AndroidX 圖示庫字串，app 介面整片英文） | **448 條全覆蓋** |
| zh-rHK 港澳繁中 | 105 條 | **448 條全覆蓋**（用詞改「導入／導出」） |
| zh-rCN 簡中 | 424 條（缺 24 條） | **448 條全覆蓋**，並修正 102 條（含 10 條真錯譯） |
| 複數句 plurals | 繁中完全沒有 | 7 組全部補上（書加入分類、刪除確認、搜尋結果數等） |
| 選單陣列 arrays | 繁中完全沒有 | 螢幕旋轉：關閉/直向/橫向；音量鍵翻頁：關閉/開啟/反向 |

修正過的 10 條簡中錯譯（值得留意）：
`backups_notice`（原譯漏掉「備份不含書籍本身」）、`goto_paper_page_dialog_count`、
`annotations_text_unavailable`、`export_failed_annotations_need_upgrade`、
`intent_launch_cant_open_book_invalid_stream`、`library_update_failed_details_malformed`、
`pref_book_wide_pages_title`、`theme_builtin_name_sepia`（「棕褐色」誤成「sepia」）、
`pref_licenses_title`、`pro_welcome_message`。

## ⚠️ 安裝前必讀（會有資料損失）
原 APK 是 `CN=蓝鲨`（www.bsh.me）簽的名人版重組包，我們沒有他那把私鑰，
所以**簽章不同 → 不能直接覆蓋安裝**，Android 會回報 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。

流程只能這樣：
1. 先在 app 內把註記／_highlight_ 匯出（設定 → 備份／匯出註解），書檔本身是檔案、不會丟。
2. 解除安裝舊的 Lithium Pro（app 資料庫會被清掉：書單、閱讀進度、書籤、註解）。
3. 安裝本次的 APK。

如果你想保留目前的閱讀進度與註解，我可以先用 adb 把
`/data/data/com.faultexception.reader` 整份備出來（需要手機連線、且已 root 或 app 允許 adb backup），
裝好新版再還原。要做的話說一聲，我寫好腳本再跑。

## 尚未驗證（需要手機）
- 實際在 Android 上切到「中國台灣／中國港澳」介面是否全部顯示繁中。
- 佔位符與 HTML 標記（`<b>`、`<a href>`、`<br/>`）在 UI 上渲染是否正常。
- 多複數句（1 本／3 本）顯示是否正確。
我已在離線層面驗證：448 條 ID 一一對應、佔位符 0 條不符、無簡體殘留、無 `您`
（僅 Google 服務原生库的 4 條仍用 `您`，那是 Google 自家繁中譯文，刻意沒動）。

## 第 2 版追加（依 AI_RULES 規則 33／34／35 逐條審計後修正）
審計工具：`audit.py`（已跑三份中文＋9 語系），規則 34 十項全查。查出的 7 類問題與修法：

| 規則 | 問題 | 處理 |
|---|---|---|
| 33 全語言＋地區變體 | `de/es/pl/pt-rBR/ru/tr` 各缺 19–24 條（上游有支持卻漏） | 全部補滿 448/448；用詞取自 Material Components AAR、ColorPickerView 上游庫、AOSP 各語系 strings.xml（見 `other-locales-fill.tsv`） |
| 34 術語不一致 | 繁中 `Send feedback` 有「傳送意見回饋／送出回饋」兩種 | 統一「傳送意見回饋」 |
| 34 術語不一致 | 繁中 `Create category` 有「建立／新增分類」 | 統一「建立分類」 |
| 34 術語不一致 | 簡中 `Search` 有「搜索／查找」 | 統一「搜索」 |
| 34 非專有名詞漏翻 | `chip_text` 繁中留英文「Chip text」 | 改「標籤文字」，簡中改「标签文字」 |
| 35／規則4 專有名詞 | 簡中 4 條把 Google Drive 翻成「Google 云端硬盘」 | 改回 `Google Drive` 並補中英間空格 |
| 34 語系互串 | 繁中檔查簡體字 | 以「簡體 exclusively 用字」清單复查，0 筆殘留（`者/建/升` 等屬繁簡同形，非誤） |

未支持語系（`fr/ja/ko/it/pt` 等 80 個）：上游 Lithium 本身就沒有任何 app 字串譯文，
只有圖示庫字串，所以切到那些語言介面仍是英文。要一併補（例如日文 343 條）跟我說，
我照同一套術語表派子代理做。

自檢結果（最終 APK 二進位資源表實測）：
`zh-rTW 457｜zh-rHK 457｜zh-rCN 458｜de/es/pl/pt-rBR/ru/tr 各 458` 條資源（字串＋複數＋陣列）。

> 以上為 0.25.0／build 102 當時的數字，已被第 3 版（0.25.2／107，9 語系各 475）取代。
> 第 2 版兩處漏網，第 3 版已補查：
> 1. 當時的 `audit.py` 查不到「雙層跳脫」與「真標籤 vs 實體」，所以 `&amp;lt;b&amp;gt;`
>    這類會讓實機顯示出字面 `<b>` 的問題整批過了關（也含 102 版自己的成品）；
>    另外 `merge-l10n.py` 當時把「上游來源」指向自己的輸出目錄，重跑會拿上次成品當基準，
>    缺漏檢查變假綠燈。兩處都已修正（見上方「本轮修掉的翻譯層缺陷」）。
> 2. 規則 35 的專有名詞只查了簡中（`Google 云端硬盘`），**波蘭語 `Dysk Google` 沒查**——
>    第 3 版已把 pl 的 4 處統一成 `Google Drive`（其他 5 個非英文語系本來就保留原名）。
