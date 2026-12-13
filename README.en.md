Complete PC and H5 walkthroughs: [Telegram demo video](https://t.me/opencss/13)

# Coin UniApp Multi-Market Trading Platform

**Crypto · Stocks · Forex · Metals**

[简体中文](README.md) | **English**

**GitHub search keywords:** multi-asset trading terminal · crypto · stocks · forex · precious metals · spot trading · leveraged contracts · options trading · H5 · PC · UniApp · Vue 2 · 多资产交易终端 · 加密货币 · 股票 · 外汇 · 贵金属

A multi-market trading front end built with UniApp and Vue 2, covering desktop H5, mobile H5, App and mini program builds. It includes market lists, candlestick charts, contract and options entry points, wallets, internationalization, multiple themes and responsive layouts.

![UniApp](https://img.shields.io/badge/UniApp-Vue%202-2B9939?style=flat-square)
![H5](https://img.shields.io/badge/H5-Responsive-1677FF?style=flat-square)
![PC](https://img.shields.io/badge/PC-Desktop-111827?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-10%20Languages-0F766E?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-4%20Skins-7C3AED?style=flat-square)

![Coin UniApp multi-market trading platform](./assets/hero.png)

## Feature Demo Videos

| PC trading workspace | H5 mobile trading |
| --- | --- |
| [![PC feature demo](./assets/hero.png)](https://t.me/opencss/13) | [![H5 mobile feature demo](./assets/markets-list.png)](https://t.me/opencss/13) |
| [Watch the PC demo on Telegram (1:11)](https://t.me/opencss/13) | [Watch the H5 demo on Telegram (0:54)](https://t.me/opencss/13) |

## Product Positioning

Coin UniApp is designed for trading products that need to present crypto assets alongside equity-style markets. It focuses on a unified market entry point, low-friction multi-platform delivery and a consistent trading interface.

The project currently focuses on front-end engineering and product interface capabilities. It does not include matching, clearing, risk management or regulatory licensing. A commercial deployment should connect its own market data, account, order, payment and risk services, and complete the required local compliance assessment.

## Product Preview

<p align="center">
  <img src="./assets/markets-list.png" width="31%" alt="Multi-market quotes" />
  <img src="./assets/options-trading.png" width="31%" alt="Options trading interface" />
  <img src="./assets/markets-metals.png" width="31%" alt="Metals and equities market list" />
</p>

| Multi-market quotes | Trading workspace | Assets and wallet |
| --- | --- | --- |
| Unified access to crypto, stocks, forex and metals | Spot, contract, perpetual and options workflows | Deposits, withdrawals, balances and bank cards |

## Core Capabilities

| Capability | Description |
| --- | --- |
| Multi-market aggregation | Crypto, stocks, forex and metals categories driven by back-end market configuration |
| Real-time quotes | WebSocket price updates, price and change refreshes, and reusable per-symbol subscriptions |
| Candlestick charts | KlineCharts with timeframe switching, pagination, symbol reloads and precision handling |
| Trading workspace | Spot, contract, perpetual and options pages with separate desktop and mobile layouts |
| Wallet system | Deposits, withdrawals, bank cards, currency selection, records and asset details |
| Internationalization | Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, Italian, Thai and Vietnamese |
| Multiple themes | Classic dark, midnight blue, graphite and light skins with runtime switching |
| Multi-platform builds | H5, App, WeChat mini program and other UniApp targets |
| Responsive experience | Dedicated PC and H5 breakpoints, fixed navigation, layer management, safe areas and scroll regions |

## Technology Stack

| Module | Technology |
| --- | --- |
| Application framework | UniApp, Vue 2.6, Vue CLI |
| State management | Vuex, Vuex Persisted State |
| UI and components | uView UI, custom shared components |
| Charts | KlineCharts |
| Internationalization | Vue I18n, JSON resources by language |
| Data access | FlyIO, WebSocket |
| Lists and pagination | z-paging, Minirefresh |
| Styling | SCSS, CSS variables, semantic theme variables |

## Quick Start

The project build depends on Node 12. Use the Node 12 environment expected by the repository.

```powershell
# Install dependencies
npm install

# Start the H5 development server
npm run serve
```

Common build commands:

```powershell
# Test H5 build
npm run build:test

# Production H5 build
npm run build:prod

# WeChat mini program
npm run build:mp-weixin

# Select a theme
npm run build:test -- --theme=black
npm run build:test -- --theme=white
npm run build:test -- --theme=navy
npm run build:test -- --theme=graphite
```

Node 12 build command:

```powershell
& 'D:\tool\PhpWebStudy-Data\app\nodejs\v12.22.12\node.exe' `
  '.\node_modules\@vue\cli-service\bin\vue-cli-service.js' `
  uni-build --mode test
```

## Page Entry Points

After starting the development server, use the following routes:

| Page | Route |
| --- | --- |
| Home | `#/` |
| Market list | `#/pages/optional/optional` |
| Options detail | `#/pages/optional/quoteDetails` |
| Contract trading | `#/pages/optional/contract` |
| Wallet | `#/pages/wallets/wallets` |
| Deposit | `#/pages/wallets/recharge` |
| Withdraw | `#/pages/wallets/withdraw` |
| Login | `#/pages/login/login` |
| Registration | `#/pages/login/regist` |

## Theme System

Themes are maintained in `src/static/config/themes.json`. Pages and components consume semantic CSS variables only.

| Theme | Page background | Card background | Header background | Footer background | Border |
| --- | ---: | ---: | ---: | ---: | ---: |
| `black` Classic dark | `#16191D` | `#22262C` | `#16191D` | `#14171B` | `#30363D` |
| `navy` Midnight blue | `#0F1B2E` | `#17243A` | `#0F1B2E` | `#0C1728` | `#2A3A55` |
| `graphite` Graphite | `#23272E` | `#30353D` | `#23272E` | `#20242A` | `#444B56` |
| `white` Light | `#F5F7FA` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#E5E7EB` |

When adding a theme, register the complete field set first and let `vue.config.js` generate the CSS variables. Do not copy theme branches into business pages.

## Project Structure

```text
src/
├─ pages/
│  ├─ index/                 Home, market news and quick entries
│  ├─ optional/              Markets, contracts, options, spot and trading detail
│  ├─ wallets/               Wallet, deposit, withdrawal and asset records
│  ├─ loan/                  Wealth products and orders
│  ├─ login/                 Login, registration and password flows
│  └─ my/                    Profile, settings, verification and messages
├─ components/
│  ├─ kline/                 K-line chart components
│  ├─ uview-ui/              uView component library
│  ├─ F-Header.vue           Desktop top navigation
│  ├─ F-Footer.vue           H5 bottom navigation
│  └─ F-Service.vue          H5 support entry point
├─ static/
│  ├─ config/                Themes, API and environment configuration
│  ├─ image/                 Page and product assets
│  └─ lang/                  Localization resources
├─ store/                    Vuex state modules
├─ styles/                   Global themes and base styles
└─ App.vue                   Global themes, navigation and system dialog styles
```

