這部份紀錄關於專案開發人員：

# 關於本專案資料夾配置

* `design`
    * 放置 papogen 的設計圖、 workflow
* `dev`
    * 腳本測試檔案與設計放置於此
* `docs`
    * 產生出來的格式可以放在這邊，主要為展示 papoGen 的產生結果所用
    * 裡頭可以看到每個資料夾，都是特定格式的產生結果的 demo
* `example`
    * 主要介紹如何使用 papoGen
* `lib`
    * 核心程式碼位置
* `res`
    * 裝 README, WIKI 需要用的圖檔資源，主要為展示用途
* `test`
    * `docs` 的來源，用來產生文檔網頁，以及配合 `dev` 當中的測試腳本做使用

> 所以除了 `lib` 之外，其餘的資料夾都會在 `.npmignore` 當中（不需要被 publish）