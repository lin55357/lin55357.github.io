林林閒雲的旅行手帳
多篇文章、多照片版部落格說明
================================

這個版本用 GitHub Pages 原生支援的 Jekyll。
寫文章只要新增一個 Markdown 檔案，
首頁會自動列出文章，不用手改首頁。
照片按文章分資料夾放，可以放很多張。
完全免費，不用買網域。
你的網址是：https://lin55357.github.io


一、第一次上傳（只要做一次）
--------------------------------
1. 登入 GitHub，點右上角「+」→「New repository」
2. Repository name 打：lin55357.github.io
3. 選 Public，按 Create repository
4. 把這個起始包解壓縮
5. 把解壓後「裡面」的全部檔案和資料夾，
   拖進倉庫上傳，按 Commit changes
   注意：不要多包一層資料夾。
   _config.yml 和 index.html 要在倉庫最外層。
6. 到倉庫 Settings → Pages
7. Source 選 Deploy from a branch
   Branch 選 main，資料夾選 / (root)，按 Save
8. 等幾分鐘，打開 https://lin55357.github.io
   就會看到部落格了。


二、新增一篇文章（以後每次都這樣）
--------------------------------
只要 3 步：

第 1 步：新增文章檔案
- 到倉庫的 _posts 資料夾
- 點 Add file → Create new file
- 檔名格式：YYYY-MM-DD-英文標題.md
  例如：2025-05-25-delphi.md
        2025-05-29-santorini.md
        2025-06-02-nafplio.md
- 內容複製 _drafts/文章範本.md，再改成自己的

第 2 步：改文章開頭和內文
文章最上面 --- 之間是設定，要改這幾行：
  title: 文章標題
  date: 2025-05-25
  categories: [希臘]
  tags: [德爾菲, 古蹟]
  cover: /images/delphi/cover.jpg
  excerpt: 首頁卡片上的一句話介紹

分類 categories 可以寫一個或多個，例如 [希臘, 美食]
標籤 tags 也可以寫多個，用逗號分開。
封面圖 cover 是首頁卡片和文章開頭的大圖。

內文用 Markdown 寫，很簡單：
  ## 小標題
  正文一段一段寫，換段空一行。

第 3 步：上傳照片並存檔
- 照片先上傳到 images/文章名/ 資料夾（看下面第三點）
- 文章裡寫放照片的語法（看下面）
- 按 Commit changes 存檔
- 等幾分鐘，首頁就會自動出現新文章，
  不用改首頁。


三、放很多照片
--------------------------------
1. 先把照片縮小一點
   - 寬度約 1600px 就夠清楚
   - 格式用 JPG
   - 每張盡量 500KB 以下，網站開起來比較快

2. 按文章建資料夾
   images/greece/        希臘總覽的照片
   images/delphi/        德爾菲那篇的照片
   images/santorini/     聖托里尼那篇的照片
   一篇文章一個資料夾，以後找照片比較方便。

3. 檔名用英文小寫和連字號
   好：delphi-theatre.jpg、santorini-cat.jpg
   不要：德爾菲照片.jpg、My Photo 1.jpg
   不要中文、不要空格，連結才不會壞。

4. 在文章裡放照片，照這樣寫一行：
   ![景點說明](/images/delphi/delphi-theatre.jpg)
   *德爾菲・古劇場*

   第一行是照片，括號裡是路徑。
   第二行左右各一個星號，是圖說，會顯示在照片下面。
   照片可以放很多張，一張一段慢慢寫。


四、免費限制提醒
--------------------------------
GitHub Pages 免費版大致限制：
- 整個網站約 1GB
- 單一檔案 100MB 上限
照片如果太多、太大，網站會變慢，上傳也會變慢，
所以照片先壓縮再上傳。
真的有一天超過，再考慮把舊照片放其他免費圖床，
先不用花錢，也不用買網域。


五、檔案說明
--------------------------------
_config.yml          部落格設定（名稱、網址），平常不用改
index.html           首頁，會自動列出全部文章，不用改
_layouts/            版型（奶油風格），平常不用改
assets/css/style.css 顏色和排版，平常不用改
_posts/              文章放這裡，一篇一個 .md 檔
_drafts/文章範本.md  複製這個來寫新文章
images/              照片放這裡，按文章分資料夾


寫幾篇，首頁就自動出現幾篇。
慢慢寫、慢慢放照片就好。



首頁有2篇文章：希臘15日行程總覽、Day 1-2 薩羅尼加（22張圖在 images/greece-day1-2/）。
上傳方式不變：解壓後把裡面全部檔案拖進 lin55357.github.io 倉庫，index.html 在最外層。
