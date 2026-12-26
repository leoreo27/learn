# learn — 一句話小頁面

這是一個練習 GitHub 完整流程的小專案。題目故意小到幾乎沒有東西：
一頁網站、一句話、一個按鈕，按下去換一句話和背景顏色。
沒有資料要存、沒有後台、沒有帳號——先把流程練熟，之後再慢慢加。

設計方向由 Chen 決定，程式由 Muse 撰寫。每一個功能都走：
issue（任務卡）→ branch（工作支線）→ pull request（合併申請）→
審核 → 合併。

## 名詞小抄

在 GitHub 畫面或對話裡看到這些詞，對照這裡：

| 詞 | 白話 | 在哪裡看到 |
| --- | --- | --- |
| repo（repository） | 專案的資料夾，放在 GitHub 上 | 網址列 `github.com/leoreo27/learn` |
| Code | 專案的檔案列表 | repo 頁面上方的分頁 |
| main | 正式版主線，大家看到的版本 | Code 分頁左上角的分支選單 |
| issue | 任務卡：這次要做什麼、怎樣算完成 | 上方 Issues 分頁 |
| branch | 工作支線，在旁邊改，不影響正式版 | PR 頁面標題下方的支線名字 |
| commit | 一次存檔，附一句說明改了什麼 | PR 的 Commits 分頁 |
| push | 把存檔推上 GitHub | 對話裡 Muse 會說「推上去」 |
| pull request（PR） | 合併申請：把支線成果申請併回正式版 | 上方 Pull requests 分頁 |
| Open | 這張申請或任務卡還開著、還沒處理完 | issue／PR 標題旁的綠色標籤 |
| Conversation | PR 的討論區，留言和合併按鈕在這裡 | PR 頁面的第一個分頁 |
| Files changed | 這次改了哪些檔案、改了哪幾行 | PR 頁面的分頁 |
| 審 PR（review） | 看成果、挑毛病，決定合併、修改或先放著 | 你試用完之後做的事 |
| merge | 合併：申請通過，支線併回正式版 | PR 頁面下方的綠色按鈕 |
| Merge pull request | 「合併這張申請」的按鈕 | PR 頁面下方 |
| Confirm merge | 按下合併後再確認一次 | 按了 Merge 之後出現 |
| Close pull request | 關閉申請，代表這條支線不要了、不合併 | PR 頁面下方，不常用 |
| conflict（衝突） | 支線和正式版改了同一行，Git 不知道聽誰的 | PR 頁面會顯示警告 |
| mergeable / clean | 跟正式版沒有衝突、可以合併 | PR 頁面下方的狀態文字 |
| 核准卡 | Muse 要動 GitHub 前，系統問 Chen 准不准 | Muse 對話裡跳出的卡片，跟審 PR 不同 |
| 前台 | 使用者看到的畫面 | 這個專案目前只有前台 |
| 後台 | 存資料、管權限的地方 | 之後接 Supabase 才會出現 |
| localStorage | 瀏覽器的小倉庫，資料存在這台裝置 | 之後存歌單之類才會用到 |
| deploy（部署／上線） | 把程式放到網路上讓別人能打開 | 之後接 Vercel 才會出現 |
| preview（預覽） | PR 還沒合併前，先試用的臨時網址 | 上線之後每個 PR 都會有 |
| API | 兩個程式講話的窗口 | 之後跟後台要資料時會用到 |
| embed／iframe | 把別人的播放器嵌進自己的頁面 | 之後做音樂頁面才會用到 |
