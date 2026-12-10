# Cloudlytics Core UIKit

[![Deploy Storybook](https://github.com/wade790720/cloudlytics-core-uikit/actions/workflows/storybook.yml/badge.svg)](https://github.com/wade790720/cloudlytics-core-uikit/actions/workflows/storybook.yml)
[![Storybook](https://img.shields.io/badge/storybook-online-FF4785?logo=storybook&logoColor=white)](https://wade790720.github.io/cloudlytics-core-uikit/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](#license)

Cloudlytics 雲策數據跨產品共用的 React / TypeScript 元件庫，每個元件的文件與互動範例都在[線上 Storybook](https://wade790720.github.io/cloudlytics-core-uikit/)。

## 目錄

- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Components](#components)
- [Contributing](#contributing)
- [License](#license)

## Background

Cloudlytics 有 CDP（用戶畫像）、RTI（即時數據）、BI 三條產品線，如果各自開發表單、日期區間、資料表格這類相同的元件，樣式與行為就會不一致。
這個元件庫主要任務集中維護這些共用元件，用 Storybook 當設計與工程共用的 SPEC，再用 Rollup 打包成 npm 套件，讓各個產品線都能安裝同一份元件。

## Install

| 工具 | 版本 |
| --- | --- |
| Node.js | 20.19 以上，用於 Storybook 與 lint |
| Node.js | 16.x，用於 `yarn build:library` |
| Yarn | 1.x |

Windows、macOS、Linux 的步驟相同：

```sh
git clone https://github.com/wade790720/cloudlytics-core-uikit.git
cd cloudlytics-core-uikit
yarn install --ignore-engines
```

部分相依套件宣告的 Node 版本範圍比較舊，實際上可以在 Node 20 執行，所以安裝時要加 `--ignore-engines`。

## Usage

### 開發 Storybook

Storybook 6 使用 webpack 的 md4 雜湊，在 Node 17 以上要先開啟舊版 OpenSSL：

```sh
# macOS / Linux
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

這個指令要用 Node 16 執行，在 Node 20 上 Rollup 外掛會出現 `Cannot set property constructor` 錯誤。打包結果輸出到 `build`，格式是 ES Modules，CSS 內嵌在 JS 裡，型別宣告也一併輸出，`react`、`react-dom`、`classnames` 則列為 peer dependencies。在其他專案中使用的方式如下：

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

檢查規則來自 [@wade790720/eslint-config](https://github.com/wade790720/eslint-config-package)，設定檔是 `eslint.config.mjs`。

## Components

| 分類 | 元件 |
| --- | --- |
| General | Button、ButtonGroup、LinkButton、Drawer、Modal、Progress、Tooltip |
| Navigation | Breadcrumbs、Dropdown、Tabs |
| Data Entry | DatePicker、RangePicker、Form 系列、InputGroup、InlineEdit、Select |
| Data Display | Avatar、Badge、Collapse、Table、Tree |
| 文件 | Icon、Typography |

![Storybook 的 Icon 文件頁](docs/banner.png)

## Contributing

發現問題可以開 [Issue](https://github.com/wade790720/cloudlytics-core-uikit/issues)，送 Pull Request 前請先確認 `yarn lint` 通過。

## License

MIT，依原專案 `package.json` 的授權宣告，著作權屬於 Cloudlytics 前端團隊。
