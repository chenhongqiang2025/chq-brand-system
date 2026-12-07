# CHQ 品牌设计系统 v1.1

CHQ 品牌视觉与组件统一参考站，基于高级商务明黄模板提取，含色彩（hex + RGB）、字体、组件、双场景、金黄流体演示、能力分层与技术栈参考指标、动效参考。

## 本地打开

双击 `index.html`，浏览器直接打开，无外部依赖。

## 登录门

HTML 末尾 `GATE` 配置：

```js
const GATE = { enabled:false, user:"chenhongqiang", pass:"123456", key:"chq_brand_gate_v1" };
```

- `enabled:false` 当前不启用；发布前如需口令访问改为 `true`。
- 账号 `chenhongqiang`，口令 `123456`。

## 目录

```
CHQ品牌设计系统_v1/
├─ web/
│  ├─ index.html      # 单文件站点
│  ├─ assets/         # 预留素材目录
│  ├─ README.md
│  └─ .nojekyll
└─ 品牌设计规范.md    # 色值/字体/组件/场景/取用规则
```

## GitHub Pages 发布

1. 仓库根目录放 `web/` 内容；`.nojekyll` 已就位。
2. Settings → Pages → 选 main 分支根目录。
3. 发布后将地址登记到 `..\..\Chq公司网站-GitHub发布版\GitHub站点总览` 清单（D. 内容与品牌 / 新增品牌设计系统类）。
4. 本站点无客户敏感信息，可公开；对外项目材料仍须单独脱敏。
