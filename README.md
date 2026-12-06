# 拼音大師 / Pinyin Master

一個在瀏覽器執行的拼音與漢字學習網頁應用：顯示拼音、筆順參考、詞典查詢，並支援拼讀示範。

## 線上使用

- https://pinyin-master-20261205b.beacon.host/?v=20261205b

## 本機開啟

用瀏覽器直接開啟本資料夾中的 `index.html` 即可（建議使用本機靜態伺服器，以避免部分瀏覽器對本地檔案的限制）：

```bash
python3 -m http.server 8080
# 然後開啟 http://localhost:8080/
```

## 語音與辭典說明

- 多數普通話拼讀音檔於執行時從公開 CDN 載入（[mp3-chinese-pinyin-sound](https://github.com/davinfifield/mp3-chinese-pinyin-sound)，The Unlicense）。若 CDN 無法使用，會退回瀏覽器的 Web Speech 語音合成。
- 本公開副本**未收錄**專案中額外的本地 `audio/` 真人錄音檔（權利歸屬未在原始檔案中明確標示，故暫不 redistribute）。線上站若含該批音檔，行為可能略有不同；本副本仍可完整操作主要功能。
- 粵語詞典資料歸屬：[CC-Canto](https://cantonese.org/) © 2015–17 Pleco Inc.，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)。
- 漢英詞典資料歸屬：[CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict) · MDBG，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。

## English

**Pinyin Master** is a browser-based Mandarin pinyin / Chinese character learning app.

- Live: https://pinyin-master-20261205b.beacon.host/?v=20261205b

Open `index.html` locally (or serve the folder with a simple static server). Phonics MP3s load from a public-domain CDN at runtime; optional local human recordings are **not** included in this public copy pending clear redistribution rights. Dictionary attribution: CC-Canto (CC BY-SA 3.0) and CC-CEDICT / MDBG (CC BY-SA 4.0).
