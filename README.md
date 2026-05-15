# 你停我拍 v5｜完整 PWA 正式產品版

這版保留 v4 的真實 App UI，新增正式產品化功能：

- 三種專用車位檢舉：母嬰／婦幼、電動車充電、身障專用
- 三張證據照片：車牌、標示、全景
- 車牌 OCR 辨識
- GPS 定位與時間戳記
- 證據完整度評分與照片品質提示
- 檢舉文字、TXT、PDF 檢舉包
- 依縣市跳轉官方檢舉／陳情入口
- 案件狀態管理
- 本機紀錄保存
- PWA 安裝設定與 App icon
- 深色模式
- v5 新增：匿名會員模式 UI、Firebase 雲端預留、案件統計、隱私權與使用條款頁

## 如何測試

直接開啟 `index.html` 可看介面。若要測試 PWA 安裝，請部署到 HTTPS 網址，例如 GitHub Pages。

## GitHub Pages 部署

1. 建立 GitHub Repository
2. 上傳本資料夾所有檔案到根目錄
3. 到 Settings → Pages
4. Source 選 Deploy from branch，branch 選 main / root
5. 等待 GitHub 產生網址

## Firebase 正式雲端化

目前 Demo 使用 localStorage。正式上線可接 Firebase：

1. 到 Firebase Console 建立專案
2. 啟用 Authentication → Anonymous 匿名登入
3. 啟用 Firestore Database
4. 啟用 Storage 儲存照片
5. 將 Web App config 貼到 `firebase-config.js`
6. 將 `saveRecord()` 與 `renderRecords()` 改成 Firestore 讀寫

## 注意

本工具只協助整理檢舉資料，實際送件與裁罰依各縣市主管機關規定。請勿公開車牌或照片進行網路公審。
