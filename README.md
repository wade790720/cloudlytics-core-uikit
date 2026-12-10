# Cloudlytics Core UIKit

![Storybook](docs/banner.png)

[![Deploy Storybook](https://github.com/wade790720/cloudlytics-core-uikit/actions/workflows/storybook.yml/badge.svg)](https://github.com/wade790720/cloudlytics-core-uikit/actions/workflows/storybook.yml)
[![Storybook](https://img.shields.io/badge/storybook-online-FF4785?logo=storybook&logoColor=white)](https://wade790720.github.io/cloudlytics-core-uikit/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](#license)

Cloudlytics 雲策數據跨產品共用的 React／TypeScript 元件庫，以 Storybook 撰寫元件文件與互動範例。

**線上 Storybook：** https://wade790720.github.io/cloudlytics-core-uikit/

## 目錄

- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Components](#components)
- [Contributing](#contributing)
- [License](#license)

## Background

Cloudlytics 有 CDP（用戶畫像）、RTI（即時數據）、BI 三條產品線，各自開發表單、日期區間、資料表格等相同元件，樣式與行為容易不一致。這個元件庫把共用元件集中維護，以 Storybook 作為設計與工程共用的文件，並透過 Rollup 打包成 npm 套件，讓各產品線安裝同一份元件。

本 repo 是 2022 年版本（v1.32.0）的封存，調整如下：

- 移除公司內部的 GitLab CI 與私有套件 registry 設定。
- ESLint 改用公開的 [@wade790720/eslint-config](https://github.com/wade790720/eslint-config-package)（ESLint 9 flat config），並修正新規則下的所有錯誤。
- 新增 GitHub Actions，推送到 `main` 時自動部署 Storybook 到 GitHub Pages。

## Install

需要的環境：

| 工具 | 版本 |
| --- | --- |
| Node.js | >= 20.19（Storybook 與 lint）；16.x（`yarn build:library`） |
| Yarn | 1.x |

Windows、macOS、Linux 步驟相同：

```sh
git clone https://github.com/wade790720/cloudlytics-core-uikit.git
cd cloudlytics-core-uikit
yarn install --ignore-engines
```

`--ignore-engines` 是因為部分 2022 年的相依套件宣告的 Node 版本範圍較舊，實際可以在 Node 20 執行。

## Usage

### 開發 Storybook

Storybook 6 使用 webpack 的 md4 雜湊，Node 17 以上要先開啟舊版 OpenSSL：

```sh
# macOS／Linux
export NODE_OPTIONS=--openssl-legacy-provider
# Windows PowerShell
$env:NODE_OPTIONS = "--openssl-legacy-provider"

yarn start   # 開發模式，開啟 http://localhost:6006
yarn build   # 建置靜態網站至 storybook-static
```

### 打包元件庫

```sh
yarn build:library
```

這個指令要用 Node 16 執行：2022 年版本的 Rollup 外掛在 Node 20 會出現 `Cannot set property constructor` 錯誤。

Rollup 會把元件與型別宣告輸出到 `build`（ES Modules，CSS 內嵌於 JS），`react`、`react-dom`、`classnames` 列為 peer dependencies。在其他專案中使用：

```tsx
import { Button } from "@frontend1/core-uikit"

export function SaveButton() {
  return <Button variant="primary">儲存</Button>
}
```

### 程式碼檢查

```sh
yarn lint
```

設定檔為 `eslint.config.mjs`，直接套用 `@wade790720/eslint-config`。

## Components

| 分類 | 元件 |
| --- | --- |
| General | Button、ButtonGroup、LinkButton、Drawer、Modal、Progress、Tooltip |
| Navigation | Breadcrumbs、Dropdown、Tabs |
| Data Entry | DatePicker、RangePicker、Form 系列、InputGroup、InlineEdit、Select |
| Data Display | Avatar、Badge、Collapse、Table、Tree |
| 文件 | Icon、Typography |

每個元件的 props 與互動範例都在 [線上 Storybook](https://wade790720.github.io/cloudlytics-core-uikit/)。

## Contributing

這是封存專案，不再新增功能。發現問題可以開 [Issue](https://github.com/wade790720/cloudlytics-core-uikit/issues)，修正建議歡迎送 Pull Request，送出前請先確認 `yarn lint` 通過。

## License

MIT，依原專案 `package.json` 的授權宣告。著作權屬於 Cloudlytics 前端團隊。
