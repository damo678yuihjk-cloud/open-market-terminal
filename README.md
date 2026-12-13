完整 PC 与 H5 功能演示：[Telegram 演示视频](https://t.me/opencss/13)

# Coin UniApp 多市场交易平台

**简体中文** | [English](README.en.md)

**GitHub 搜索关键词：** 多资产交易终端 · 加密货币 · 股票 · 外汇 · 贵金属 · 现货交易 · 合约杠杆 · 期权交易 · H5 · PC · UniApp · Vue 2 · crypto trading · multi-asset terminal · forex · stocks · metals

**加密货币 · 股票 · 外汇 · 贵金属**

一个基于 UniApp + Vue 2 构建的多市场交易前端工程，覆盖桌面 H5、移动 H5、App 与小程序构建，内置行情列表、K 线图表、合约与期权交易入口、钱包、国际化、多主题和响应式布局。

![UniApp](https://img.shields.io/badge/UniApp-Vue%202-2B9939?style=flat-square)
![H5](https://img.shields.io/badge/H5-Responsive-1677FF?style=flat-square)
![PC](https://img.shields.io/badge/PC-Desktop-111827?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-10%20Languages-0F766E?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-4%20Skins-7C3AED?style=flat-square)

![Coin UniApp 多市场交易平台](./assets/hero.png)

## 功能演示视频

| PC 专业交易端 | H5 移动交易端 |
| --- | --- |
| [![PC 端功能演示](./assets/hero.png)](https://t.me/opencss/13) | [![H5 移动端功能演示](./assets/markets-list.png)](https://t.me/opencss/13) |
| [在 Telegram 查看 PC 端视频（1 分 11 秒）](https://t.me/opencss/13) | [在 Telegram 查看 H5 端视频（54 秒）](https://t.me/opencss/13) |

## 项目定位

Coin UniApp 面向需要同时承载加密资产与股票类市场展示的交易产品，强调统一行情入口、低门槛多端交付和一致性的交易界面体验。

项目当前聚焦前端工程能力与产品界面。实际商用部署时，需要对接自有行情、账户、订单、支付与风控服务，并完成所在地业务合规评估。

## 产品预览

<p align="center">
  <img src="./assets/markets-list.png" width="31%" alt="多市场行情" />
  <img src="./assets/options-trading.png" width="31%" alt="期权交易界面" />
  <img src="./assets/markets-metals.png" width="31%" alt="贵金属与股票行情" />
</p>

| 多市场行情 | 交易界面 | 资产与钱包 |
| --- | --- | --- |
| 加密货币、股票、外汇、贵金属统一入口 | 现货、合约、永续合约、期权等交易能力 | 充值、提现、资产、银行卡等多种业务页面 |

## 核心能力

| 能力 | 说明                                   |
| --- |--------------------------------------|
| 多市场聚合 | 加密货币、股票、外汇、贵金属分类展示，市场类型由后端配置驱动       |
| 实时行情 | WebSocket 行情推送、价格与涨跌幅刷新、单币种订阅复用      |
| K 线图表 | 基于 KlineCharts，支持周期切换、历史分页、切币重载和精度适配 |
| 交易工作区 | 现货、秒合约、永续合约、期权页面，支持 PC 与移动端独立布局      |
| 钱包体系 | 充值、提现、银行卡、币种选择、记录查询和资产详情             |
| 国际化 | 简体中文、繁体中文、英语、日语、韩语、德语、法语、意大利语、泰语、越南语 |
| 多主题 | 经典黑灰、午夜蓝、石墨灰、白色完整皮肤，支持运行时切换          |
| 多端工程 | H5、App、微信小程序及其他 UniApp 平台构建脚本        |
| 响应式体验 | PC 和 H5 独立断点、固定导航、弹层层级、安全区和滚动区域处理    |


## 主题系统

项目主题统一维护在 `src/static/config/themes.json`，页面和组件只消费语义 CSS 变量。

| 主题 | 页面背景 | 卡片背景 | 顶栏背景 | 底栏背景 | 边框 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `black` 经典黑灰 | `#16191D` | `#22262C` | `#16191D` | `#14171B` | `#30363D` |
| `navy` 午夜蓝 | `#0F1B2E` | `#17243A` | `#0F1B2E` | `#0C1728` | `#2A3A55` |
| `graphite` 石墨灰 | `#23272E` | `#30353D` | `#23272E` | `#20242A` | `#444B56` |
| `white` 白色 | `#F5F7FA` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#E5E7EB` |

新增主题时，优先在注册表补充完整字段，由 `vue.config.js` 统一生成 CSS 变量，不在业务页面复制主题分支。
