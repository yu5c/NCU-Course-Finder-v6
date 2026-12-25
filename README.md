# NCU Course Finder（個人部署版）

這是我為個人使用而複製、修改及部署的 NCU Course Finder，**不是原作者官方維護或營運的服務**。

- **原始專案／出處：** [zetaraku/NCU-Course-Finder-v6](https://github.com/zetaraku/NCU-Course-Finder-v6)
- **原作者：** Raku Zeta
- **我的部署網址：** [https://yu5c.github.io/NCU-Course-Finder-v6/](https://yu5c.github.io/NCU-Course-Finder-v6/)
- **課程資料來源：** [我的 DataFetcher 副本](https://github.com/yu5c/NCU-Course-Finder-DataFetcher-v2)，其上游為 [zetaraku/NCU-Course-Finder-DataFetcher-v2](https://github.com/zetaraku/NCU-Course-Finder-DataFetcher-v2)

## 個人修改

- 改用 GitHub Actions 建置，並部署到 GitHub Pages。
- 課程資料由我的 DataFetcher 副本更新；排程預定在台灣時間每日 01:05、05:05、09:05、13:05、17:05、21:05。
- 網站透過公開的課程資料 JSON 載入資料。

## 本機執行

需要 Node.js。安裝相依套件並啟動開發伺服器：

```sh
npm install
npm run dev
```

建立正式版及本機預覽：

```sh
npm run build
npm run preview
```

## 授權與致謝

原始專案以 MIT License 授權。此副本保留原始授權與著作權聲明；請參閱 [`LICENSE`](./LICENSE)。感謝原作者及貢獻者提供此專案。
