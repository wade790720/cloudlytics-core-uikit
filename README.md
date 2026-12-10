# Cloudlytics Core UIKit

Cloudlytics 雲策數據跨產品共用的 React／TypeScript 元件庫，供 CDP（用戶畫像）、RTI（即時數據）、BI 三條產品線使用，以 Storybook 撰寫元件文件與互動範例。

**線上 Storybook：** https://wade790720.github.io/cloudlytics-core-uikit/

> 本 repo 為 2022 年版本的封存，移除了公司內部的 GitLab CI 與私有套件設定，ESLint 改用公開的 [@wade790720/eslint-config](https://github.com/wade790720/eslint-config-package)。

## 內容

- **General：** Button、ButtonGroup、LinkButton、Drawer、Modal、Progress、Tooltip
- **Navigation：** Breadcrumbs、Dropdown、Tabs
- **Data Entry：** DatePicker、RangePicker、Form 系列、InputGroup、InlineEdit、Select
- **Data Display：** Avatar、Badge、Collapse、Table、Tree
- **文件：** Icon、Typography

## 技術

React、TypeScript、Sass、Storybook 6、Rollup（打包為 npm 套件，輸出 ES Modules 與型別宣告，React 列為 peer dependency）、semantic-release。

## 開發

需要 Node.js 20 以上。

```sh
yarn install --ignore-engines
```

### `yarn start`

啟動 Storybook 開發模式，開啟 [http://localhost:6006](http://localhost:6006)。Node 17 以上需要先設定 `NODE_OPTIONS=--openssl-legacy-provider`。

### `yarn build`

建置 Storybook 靜態網站至 `storybook-static`。推送到 `main` 時，GitHub Actions 會自動建置並部署到 GitHub Pages。

### `yarn build:library`

透過 Rollup 將元件與型別定義打包至 `build`，讓外部專案安裝後可直接使用 TypeScript 型別提示。

### `yarn lint`

使用 [@wade790720/eslint-config](https://github.com/wade790720/eslint-config-package)（ESLint 9 flat config）檢查 `src`。設定檔為 `eslint.config.mjs`。
