真空技術士題庫 PWA 安裝說明
==========================

一、資料夾內容
  index.html              App 主程式
  qbank.js                題庫（424 題，含圖片）
  manifest.webmanifest    App 名稱、圖示設定
  sw.js                   離線快取
  apple-touch-icon.png    iPhone 主畫面圖示
  icon-192.png / icon-512.png / icon-maskable-512.png   其他尺寸圖示

二、在電腦上直接試用
  解壓縮後，直接用瀏覽器打開 index.html 就能刷題（不需要網路）。
  但「加入主畫面」和離線 App 功能，一定要放到 https 網站上才有。

三、放上網站
  1. 把整個資料夾的檔案上傳到網站空間的同一個資料夾，例如：
     https://你的網站/quiz/
  2. 網址一定要是 https，否則離線功能無法啟用。
  3. 免費做法：GitHub Pages
     (1) 在 GitHub 建立一個公開的 repository
     (2) 把這些檔案上傳到 repository 根目錄
     (3) Settings → Pages → Branch 選 main → Save
     (4) 約 1 分鐘後會得到 https://帳號.github.io/repository名稱/

四、在 iPhone 上安裝
  1. 用 Safari 打開上面的網址（一定要用 Safari）
  2. 點下方「分享」按鈕 → 「加入主畫面」→「新增」
  3. 主畫面會出現紅色「真空題庫」圖示，點開就是全螢幕 App
  4. 第一次開啟後，之後沒有網路也能使用

五、更新題庫
  1. 換掉 qbank.js
  2. 打開 sw.js，把第一行的版本號加 1，例如 'vacq116-v2-2' 改成 'vacq116-v2-3'
  3. 上傳後，使用者重新開啟 App 一到兩次就會換成新版
  注意：作答紀錄是用「題號編號」記錄的，如果新題庫的題號順序改變，
        舊的作答紀錄和錯題本會對到不同的題目，建議同時請使用者按「清除作答紀錄」。

六、注意事項
  - 作答紀錄和錯題本只存在這支手機的這個 App 裡，不會同步到其他裝置。
  - 從主畫面打開的 App 和在 Safari 裡打開的網頁，紀錄是分開的。
  - 如果一段時間沒有打開，iOS 有可能會清掉網頁資料（包含作答紀錄）。
