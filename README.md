# Pulipuli-Blog
擺放blog.pulipuli.info各種資料的儲存庫

````
git clone --depth=1 https://github.com/pulipulichen/Pulipuli-Blog.git
````

https://pulipulichen.github.io/Pulipuli-Blog/

https://github.com/pulipulichen/Pulipuli-Blog/issues

# 如何修改測試內容

1. 用Live Server開啟
2. 確認 http://127.0.0.1:5501/lib-for-link/dist/admin-tools.js 可以連線
3. `curl https://get.telebit.io/ | bash`
4. `~/telebit http 5501` sweet-pug-22.telebit.io
5. 確認 https://sweet-pug-22.telebit.io/lib-for-link/dist/admin-tools.js 可以連線

# 已知錯誤訊息

## 20230621-2358 來自FB
````
Error with Permissions-Policy header: Unrecognized feature: 'ambient-light-sensor'.
Error with Permissions-Policy header: Unrecognized feature: 'bluetooth'.
````

# Reference
- Semantic UI: https://semantic-ui.com/collections/grid.html
- Semantic UI icon: https://semantic-ui.com/elements/icon.html

## package.json
https://ithelp.ithome.com.tw/articles/10158140
````
npm init
````

## 安裝套件的方法
````
npm-link-save [package-name] --save-dev
````

盡可能降低連線數
http://blog.pulipuli.info/2007/05/blog-post_7346.html

# Selenium
https://seleniumhq.github.io/selenium/docs/api/javascript/index.html
https://www.cnblogs.com/fnng/p/5854875.html

Selenium的運作需要driver，我這邊只測試Chrome，請下載最新版，有不同的平台
http://chromedriver.storage.googleapis.com/index.html?path=73.0.3683.20/

## Windows平台
解壓縮後放到node.js安裝環境，例如：
C:\Program Files\nodejs

## Linux平台
解壓縮放到以下路徑，需要有root權限
/usr/bin/
還要記得打開所有的執行權限
確認指令列可以直接執行 `chromedriver` 即可

https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/lib/until.html#titleIs

## 建立測試案例
使用Chrome瀏覽器的Selenium IDE編輯器來建立案例吧
如果案例裡面有需要等待的AJAX，請使用 `pause` 指令來等待

Font Awesome icon: https://fontawesome.com/icons?d=gallery&m=free

----

# Blogger

- pageType: index, archive, item
- Blog draft image link parser: https://pulipulichen.github.io/Pulipuli-Blog/user-js-css/blog-draft-image-parser/

-----

# 自動轉發

Private document:
https://docs.google.com/document/d/1lkQwKG22HN9OlRztyRUPI6WplEOEn427fnw7nk0DRCQ/edit

----

# 檢視廣告

https://colab.research.google.com/drive/1trktjoOK2tc9GdSmMHTAsQRaoHTRacfX

## GitHub Actions 正式編譯與發布（#130）

1. 開啟 [Actions](https://github.com/pulipulichen/Pulipuli-Blog/actions/workflows/build-deploy-pages.yml)，選擇 **Run workflow**，分支選 master。
2. Workflow 使用既有 Docker image 及 `npm run d4.webpack-build-production`，重新建立 `lib-for-link/dist/`、驗證 JS、保留既有靜態資源，成功後才提交產物至 master。
3. 保留 GitHub Pages 的 master / (root) 分支發布模式；Workflow 主動要求 Pages build，並比對公開資源內容。若 API 請求被拒，查看 Actions 記錄並在 Pages 既有部署工作流程手動重跑；不需要任意更改發布來源。
4. npm 依賴目前無 lockfile，沿用 Dockerfile 的 npm install；Docker image 使用舊版 Node.js，後續應另行升級及固定依賴。
5. Workflow 檔案變更也會觸發一次驗證，其他一般 commit 不會觸發正式編譯。

### Blogger 範本更新（#129）

GitHub Pages 發布資源不會自動更新 Blogger 主題。請先備份 Blogger 主題，再開啟 [範本產生器](https://pulipulichen.github.io/Pulipuli-Blog/template-builder/)，選擇 GitHub host，複製產生的範本並貼到 [Blogger 主題 HTML 編輯器](https://www.blogger.com/blogger.g?blogID=16607461#templatehtml)，儲存後檢查首頁、文章頁、手機版。Podcast 改成 YouTube 播放清單連結，基礎 CSS 放入 b:skin，以免 JS 載入失敗時完全失去樣式。
