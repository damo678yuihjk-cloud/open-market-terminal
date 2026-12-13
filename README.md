# Coin UniApp 多市场交易平台

**加密货币 · 股票 · 外汇 · 贵金属**

一个基于 UniApp + Vue 2 构建的多市场交易前端工程，覆盖桌面 H5、移动 H5、App 与小程序构建，内置行情列表、K 线图表、合约与期权交易入口、钱包、国际化、多主题和响应式布局。

![UniApp](https://img.shields.io/badge/UniApp-Vue%202-2B9939?style=flat-square)
![H5](https://img.shields.io/badge/H5-Responsive-1677FF?style=flat-square)
![PC](https://img.shields.io/badge/PC-Desktop-111827?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-10%20Languages-0F766E?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-4%20Skins-7C3AED?style=flat-square)

![Coin UniApp 多市场交易平台](./assets/hero.png)

## 项目定位

Coin UniApp 面向需要同时承载加密资产与股票类市场展示的交易产品，强调统一行情入口、低门槛多端交付和一致性的交易界面体验。

项目当前聚焦前端工程能力与产品界面，不包含撮合、清算、风控或合规资质。实际商用部署时，需要对接自有行情、账户、订单、支付与风控服务，并完成所在地业务合规评估。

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

| 能力 | 说明 |
| --- | --- |
| 多市场聚合 | 加密货币、股票、外汇、贵金属分类展示，市场类型由后端配置驱动 |
| 实时行情 | WebSocket 行情推送、价格与涨跌幅刷新、单币种订阅复用 |
| K 线图表 | 基于 KlineCharts，支持周期切换、历史分页、切币重载和精度适配 |
| 交易工作区 | 现货、合约、永续合约、期权页面，支持 PC 与移动端独立布局 |
| 钱包体系 | 充值、提现、银行卡、币种选择、记录查询和资产详情 |
| 国际化 | 简体中文、繁体中文、英语、日语、韩语、德语、法语、意大利语、泰语、越南语 |
| 多主题 | 经典黑灰、午夜蓝、石墨灰、白色完整皮肤，支持运行时切换 |
| 多端工程 | H5、App、微信小程序及其他 UniApp 平台构建脚本 |
| 响应式体验 | PC 和 H5 独立断点、固定导航、弹层层级、安全区和滚动区域处理 |

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 应用框架 | UniApp、Vue 2.6、Vue CLI |
| 状态管理 | Vuex、Vuex Persisted State |
| UI 与组件 | uView UI、自定义公共组件 |
| 图表 | KlineCharts |
| 国际化 | Vue I18n、分语言 JSON 资源 |
| 数据通信 | FlyIO、WebSocket |
| 列表与分页 | z-paging、Minirefresh |
| 样式 | SCSS、CSS Variables、多主题语义变量 |

## 快速开始

项目构建依赖 Node 12，推荐使用仓库约定的 Node 12 环境。

```powershell
# 安装依赖
npm install

# 启动 H5 开发服务
npm run serve
```

常用构建命令：

```powershell
# 测试环境 H5
npm run build:test

# 生产环境 H5
npm run build:prod

# 微信小程序
npm run build:mp-weixin

# 指定主题
npm run build:test -- --theme=black
npm run build:test -- --theme=white
npm run build:test -- --theme=navy
npm run build:test -- --theme=graphite
```

Node 12 构建命令：

```powershell
& 'D:\tool\PhpWebStudy-Data\app\nodejs\v12.22.12\node.exe' `
  '.\node_modules\@vue\cli-service\bin\vue-cli-service.js' `
  uni-build --mode test
```

## 页面入口

开发服务启动后，可访问以下路由进行预览：

| 页面 | 路由 |
| --- | --- |
| 首页 | `#/` |
| 市场列表 | `#/pages/optional/optional` |
| 期权详情 | `#/pages/optional/quoteDetails` |
| 合约交易 | `#/pages/optional/contract` |
| 钱包 | `#/pages/wallets/wallets` |
| 充值 | `#/pages/wallets/recharge` |
| 提现 | `#/pages/wallets/withdraw` |
| 登录 | `#/pages/login/login` |
| 注册 | `#/pages/login/regist` |

## 主题系统

项目主题统一维护在 `src/static/config/themes.json`，页面和组件只消费语义 CSS 变量。

| 主题 | 页面背景 | 卡片背景 | 顶栏背景 | 底栏背景 | 边框 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `black` 经典黑灰 | `#16191D` | `#22262C` | `#16191D` | `#14171B` | `#30363D` |
| `navy` 午夜蓝 | `#0F1B2E` | `#17243A` | `#0F1B2E` | `#0C1728` | `#2A3A55` |
| `graphite` 石墨灰 | `#23272E` | `#30353D` | `#23272E` | `#20242A` | `#444B56` |
| `white` 白色 | `#F5F7FA` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#E5E7EB` |

新增主题时，优先在注册表补充完整字段，由 `vue.config.js` 统一生成 CSS 变量，不在业务页面复制主题分支。

## 项目结构

```text
src/
├─ pages/
│  ├─ index/                 首页、市场资讯与快捷入口
│  ├─ optional/              市场、合约、期权、现货与交易详情
│  ├─ wallets/               钱包、充值、提现和资产记录
│  ├─ loan/                  理财产品与订单
│  ├─ login/                 登录、注册和密码流程
│  └─ my/                    个人中心、设置、实名与消息
├─ components/
│  ├─ kline/                 K 线图表组件
│  ├─ uview-ui/              uView 组件库
│  ├─ F-Header.vue           PC 顶部导航
│  ├─ F-Footer.vue           H5 底部导航
│  └─ F-Service.vue          H5 客服入口
├─ static/
│  ├─ config/                主题、接口与环境配置
│  ├─ image/                 页面与产品资源
│  └─ lang/                  多语言资源
├─ store/                    Vuex 状态模块
├─ styles/                   全局主题和基础样式
└─ App.vue                   全局主题、导航与系统弹窗样式
```

## 工程规范

- 主题开发入口：`.agents/skills/coin-uniapp-theming/SKILL.md`
- 页面 UI 与弹层层级规范：`.agents/skills/coin-uniapp-theming/references/theme-ui-standards.md`
- 主题验收入口：`.agents/skills/coin-uniapp-theming/references/verification.md`
- 主题注册表：`src/static/config/themes.json`
- 系统错误弹框在 H5 使用最高业务提示层，交易弹框不得遮挡接口错误。
- 纯视觉需求不得改变接口参数、路由、校验、计算和提交行为。

## 二次开发建议

该项目适合继续扩展以下方向：

- 对接真实账户、下单、持仓、账单和风控服务。
- 增加行情权限、K 线权限、实时推送重连与降级策略。
- 接入完整实名认证、支付渠道、合规披露与运营后台。
- 增加自动化测试，覆盖交易提交、钱包状态、弹层层级和多语言布局。
- 对生产环境执行安全审计、性能预算、监控告警与发布回滚验证。

## 风险说明

数字资产和衍生品交易风险较高。本项目提供的是前端产品示例与工程基础，不构成投资建议、收益承诺或合规背书。正式上线前，应独立完成法律合规、信息安全、资金安全、业务连续性和交易风险控制评估。
