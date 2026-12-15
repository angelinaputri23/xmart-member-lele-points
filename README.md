
# XMART Member · LELE · Points Dashboard 會員 · LELE · 點數看板
Member list · LELE telecom sales (CMS vs NEC) · Point redemption　會員名單 · LELE 電信卡銷售 · 點數兌換

The website reads the **Google Sheet** live and builds every chart from it:
https://docs.google.com/spreadsheets/d/1m7CJ0gsLEhTL9FB7_gJY_3WfxrgBoSWP60SZgTA8MNU/edit
If the sheet can't be read, the site falls back to `data/xmart_member_lele_points.xlsx`.
網站直接讀取 Google 試算表；讀不到時改用 data 資料夾的 Excel。

To use another sheet, change `SHEET_ID` near the top of the script in `index.html`. The sheet must be shared as **Anyone with the link → Viewer**.

## Files 檔案
| File | Purpose 用途 |
|---|---|
| `index.html` | **Live** dashboard, reads the Google Sheet 即時看板（讀取 Google 試算表） |
| `xmart-member-lele-points-snapshot.html` | **Snapshot**: the same dashboard with the data stored inside the file, so it needs no Google Sheet or GitHub. Open it directly or send it to someone. 快照版：資料存在檔案內，可直接開啟或傳送 |

## Set up GitHub Pages 開啟 GitHub Pages
1. Create a repo named `xmart-member-lele-points`, then upload `index.html` and `README.md` to the repo root. The logo is built into `index.html`, so no `assets/` folder is needed. 標誌已內嵌於 index.html。 The website reads all data straight from the Google Sheet, so no Excel file is needed on GitHub. 網站直接讀取 Google 試算表，GitHub 上不需要 Excel 檔。
2. Go to **Settings → Pages → Build and deployment → Deploy from a branch**, pick `main` and `/ (root)`, then save.
3. The site will be at `https://<username>.github.io/xmart-member-lele-points/`.

## How to update 更新方式
Only paste or type into the **orange tabs**. Everything else updates by itself. 只需在橘色工作表貼上或輸入。

| When 時間 | Data 資料 | Put into 貼到 | How 方式 |
|---|---|---|---|
| Every day 每天 | `member_list.csv` | **1 Members 會員** | Copy all rows except the header and paste them at the first empty row, column A. A member pasted twice is counted once. |
| Every day 每天 | `store_staff_referrals.xlsx` | **2 Staff 店員推薦** | Same: copy all rows except the header and paste them at the first empty row, column A. |
| Every day 每天 | LINE@ new members (manual) | **3 LINE@ 手動輸入** | Find the date and type each store's number in the yellow cells. |
| Every day 每天 | `mall_orders.xlsx` | **4 LELE 訂單** | Paste the **whole export every time** (all rows except the header) at the first empty row, column A — no need to pick only the new rows. Rows that appear twice are counted once, and the newest copy wins. When the tab gets long: **Data → Data cleanup → Remove duplicates**. Orders are counted on the **payment date 付款日期**. |
| Every week 每週 | NEC 商品彙總銷售報表, one per store | **5 NEC 電信卡** | Paste the block starting in **column B**, then pick the store code in column A of the block's first row. |
| Every month 每月 | Voucher table (Store code · Store name · Product code · Product name · Voucher qty) | **6 Voucher 兌換** | Paste the 5 columns starting in **column B**, the same table you keep in Point_Redemptions. Type the month (e.g. `2026-12`) in column A and fill it down, then add the month with its dates in **Settings 設定 → C**. |
| Every month 每月 | Points transactions (the rows under the voucher table) | **7 Points Log 點數紀錄** | Paste starting in **column B** (Transaction ID · Points · Type · Message · Store). Type the same month in column A and fill it down. |

**After updating 更新後:** nothing else is needed. Open the website and click **Reload 重新載入**, and the new data appears. Google Sheets saves automatically.

## Snapshot 快照
- If the Google Sheet can't be read, the website shows a red message instead of old data. Check that the sheet is shared as **Anyone with the link – Viewer**. 若無法讀取試算表，網站會顯示紅色提示，不會顯示舊資料。
- In the live site, click **📸 Download snapshot 下載快照**. You get a new `xmart-member-lele-points-snapshot-YYYY-MM-DD.html` with today's data inside.
- A snapshot shows the data as it was when you saved it. It does not change when the Google Sheet changes.
- Snapshots still need an internet connection for the chart library.

## Member join rules 會員加入規則
- **APP member:** for each store and day, the dashboard takes the **bigger** of the member list count (Acquisition Store) and the staff referral count. **OTHER** is all new members that day minus the store numbers. HQ referrals (總部人員) count as OTHER.
- **LELE phone cards:** cards sold through LELE, per checkout store and order date.
- **LINE@:** typed in by hand.
- **History:** up to 9 Dec, the daily numbers come from the old weekly report. The totals start from the DEC WEEK 2 "Last Update" figures (up to 6 Dec). Both dates can be changed in Settings 設定 → D.
- The **Weekly Report 週報** sheet and the website's **Join Progress** tab use the same layout as the old weekly report.

## Redeemed points 點數兌換
- **Budget used** = vouchers × unit cost (成本 × the "Cost × (5% tax)" setting, 1.05 by default). **What we lose** = vouchers × selling price (售價). Both come from the **Products 商品資料** sheet, which holds prices, costs and categories from the Store Analysis.
- Branches that are missing from a month's voucher table are hidden for that month.
- The **points log** has no store info, so it is shown for all branches together. Redeemed = voucher claims + LELE purchases. Held and reversed points are shown separately.

## Settings 設定
- **Stores:** status (Active / Closed), app member target, starting members, and the store names used in each export.
- **Points per NT$1:** 100, based on the LELE orders.
- **Voucher periods:** one row per monthly export, with its name and dates.

## Closed days 休店
If a store is closed (holiday, renovation…), add a tab named exactly **`8 Closed 休店`** with these headers in row 1: `Store 門市 | From 開始 | To 結束 | Note 備註`. One row per closure, e.g. `TN01 | 2026-10-04 | 2026-10-10 | 休假`. The Telecom page then shows that week as **Closed 休店** instead of “NEC report not pasted”.
門市休假時，在「8 Closed 休店」填入門市代碼與起訖日期，電信卡頁面會顯示「休店」而不是缺資料。

## Card cost & profit 電信卡成本與毛利
The website knows the cost price of each phone card (from the purchase price list) and shows **Profit** on the LELE Top-up page and **profit per card type** on the Telecom page. Profit = sales − cost. *After points* = cash received − cost, i.e. what is left once the points discount is paid.
When a cost changes, add a tab **`9 Card Cost 電信卡成本`** with columns `商品編號 | NEC | 成本` (same as the price list) — its costs replace the built-in ones.
網站已內建各電信卡成本，可在 LELE 與電信卡頁面看到毛利。成本變動時，新增「9 Card Cost 電信卡成本」分頁覆蓋即可。

## Official numbers 正式數字
The **website** is the official number. The Weekly Report tab in the Excel / Google Sheet is only a backup and can differ slightly (for example, it counts LELE by order date).
以網站數字為準；試算表中的週報僅供備份。

## Privacy 個人資料
The Google Sheet is shared by link, so anyone with the link can open it. Before or after pasting the member list, clear the **Email, Phone Number and Arc Number** columns — the dashboard does not need them. The website shows names masked (e.g. `Je***l`), and snapshots contain no email or phone.
試算表以連結分享，請刪除 Email、電話與居留證號欄位。網站上的姓名會遮蔽。

## Warnings 提醒
The Overview shows a yellow box when data looks out of date: LELE or staff referrals behind the member list, LINE@ days not typed, or the sheet read in CSV mode.
資料不完整時，總覽會顯示黃色提醒。

## Language 語言
Use the **EN / 中文** button at the top right. Only one language is shown at a time, and the website remembers the choice on each computer.
點右上角 **EN / 中文** 切換語言，一次只顯示一種語言，瀏覽器會記住選擇。

## Notes 說明
- Members are grouped by **Acquisition Store**. A blank store counts as *Other 其他*.
- LELE orders that are cancelled, expired, refunded or unpaid (取消, 逾期, 退, 未付, 待付) are not counted. Duplicates are not counted either.
- NEC weeks are matched with CMS (LELE) orders dated inside the same week. CMS higher than NEC is shown in red, which usually means that store's NEC week has not been pasted yet.
- The **Est. value** of vouchers is voucher qty × average selling price in that export. It is a retail estimate, not cost.
- Open the site from GitHub Pages rather than by double-clicking the file, because browsers block local file loading. You can also use the **Open workbook** button.
