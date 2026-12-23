# Unpacks Market 联盟测评站 · 项目交接摘要

> 用途：把本摘要整段复制到电脑端 WorkBuddy，它即可无缝接手本项目，无需重新摸索。
> 整理日期：2026-12-20

---

## 0. 最重要的红线（务必遵守）

**所有修改仅限「文章正文代码」。主题代码、模板区代码、分类设置、首页结构等全局代码一律不要修改。**
用户明确强调过多次：只在文章正文里加样式、加脚本、改结构；不要动 Blogger 主题 HTML、不要动模板区块。

**绝对不要隐藏、删除或阻断商品板块/分类页面。** 即使只是想调整首页布局，也不能让商品页变成 404。

> **事故教训（2026-12-23 补充）**：2026 年 12 月曾因修改主题并隐藏商品板块，导致大量商品页返回 404、全站搜索展现归零；5 天后恢复原主题和首页后流量恢复，但 Google 重新抓取和索引仍需时间。商品页是联盟站核心资产，任何全局改动前必须先完整备份，异常时立即回滚。

---

## 1. 站点与账号基础信息

| 项目 | 值 |
|------|----|
| 站点 | https://www.unpacksmaket.com |
| Blogger Blog ID | `4627673861723507016` |
| Amazon 联盟标签 | `syysdt-20`（链接统一带 `tag=syysdt-20`） |
| GitHub 图片仓库 | `qujianguo1/unpacksmarket-blog-assets` |
| GitHub 图片基址 | `https://raw.githubusercontent.com/qujianguo1/unpacksmarket-blog-assets/main/` |
| GitHub App | `CodeBuddy-Connector`（曾因 403 重装并重新授权仓库后恢复） |

**Blogger 授权状态**：用户给的是临时授权，**不要主动撤销**，等用户明确说"取消"时再调用 Google OAuth revoke 并验证返回 401。Access token 会过期，过期后用户会提供新 token（本摘要不保存任何 token 原文）。

---

## 2. 已发布文章与 Post ID

| 文章 | Post ID | 备注 |
|------|---------|------|
| Levoit Core 300S | `851771137312683966` | 实际 URL 为 `/2026/12/levoit-core-300s-air-purifier-review.html`（不是 2026/11） |
| Levoit Core 400S | `7725019347710664280` | 商品类，5 张轮播图已全部换成 Blogger 托管图 |
| Shopify vs WooCommerce | `3593796579343684985` | SaaS 类 |
| Zendrop | `4460117824951323943` | SaaS 类，5 张轮播 + 5 张正文长图全为 Blogger 图 |
| FastMoss | `3567963834624279366` | SaaS 类 |

Blogger API 端点：
- 读取/更新：`GET|PUT|PATCH https://www.googleapis.com/blogger/v3/blogs/{BLOG}/posts/{POST_ID}`
- 发布：`POST https://www.googleapis.com/blogger/v3/blogs/{BLOG}/posts?isDraft=false`

---

## 3. 两类文章标准（已确认，直接沿用）

### 通用结构（商品类 / SaaS 类都要有）
1. 主题测评数据 `kc-review-data`
2. 主题按钮数据 `kc-review-actions-data`
3. 原生轮播 `#post-slider` / `#postslider`，含 `#postsliderNext`、`#postsliderPrev`、5 个 `li`
4. `<!--more-->` 首页摘要截断
5. Description / Specification 双页签
6. 底部 CTA 按钮
7. 联盟披露
8. Sources
9. 资料核查日期 + 价格/功能变动声明

### 商品类
- 5 张原创商品图，1000×1000 px，优先 WebP，必须公开 HTTPS。
- 第一张同时作为轮播首图 + 首页摘要图 + SEO 封面（`og:image`）。
- 图片顺序：封面主图 → 核心结构/细节 → 使用场景 → 功能/操作 → 购买注意事项。
- Description 内容：标题、快速结论、目录、分节测评、优缺点、购买检查项、FAQ、最终结论。
- Specification 内容：型号、尺寸、核心参数、兼容性、价格说明、测评方法、核查日期。
- Amazon 按钮文案：`Check Price on Amazon` / `View on Amazon`。
- 标签：具体家居分类在前，`Reviews` 在后（如 Levoit 用 `Home Essentials`、`Reviews`）。

### SaaS 类
- 5 张真实网页截图，1000×1000 px，**禁止 AI 示意图冒充网页截图**。
- 截图来自官网/真实后台/公开可验证页面，注明页面名称、来源、核查日期。
- Description 内容：适用人群、核心功能、价格与费用、优缺点、替代方案、FAQ、最终结论。
- Specification 内容：平台类型、核心功能、费用、支付、集成、支持、适用人群、测评方法、核查日期。
- CTA 链接到真实官网/服务页，不伪装成商品购买链接。
- 标签顺序：`Ecommerce`、`Platform Tools`（Shopify 那篇）；Zendrop 按实际分类。

### 合规
- 不虚构亲自测试/实验室数据/用户评价。没实测就写明：`Research-based review; not personally tested by this site`。
- 数据来自官网、公开参数、第三方测评、公开用户评价。
- 文末必须有 Sources、联盟披露、核查日期、价格变动声明。
- **第一个标签很关键**：Related products 会读取第一个标签，别用错品类。

---

## 4. 页签按钮配色标准（最新确认）

Description / Specification 两个页签必须做成**显眼按钮**，颜色跟随文章金色主色，不固定蓝色：
- 激活态：金底 `#bf7c20` + 白字
- 未激活态：浅米底 `#faf6f0` + 深棕字 `#6b5a45` + 边框 `#e6d4bf`
- 悬停态 = 激活态

在**正文末尾**追加 `<style id="um-gold-tabs">` 统一覆盖（同时兼容 `.fm-tab-button` 与 `ul.tabs li` 两种页签结构），不影响切换功能与 panel 显隐。此样式只写在文章正文内，不改主题代码。已注入五篇文章，切换已验证正常。

---

## 5. 【核心运作流程】图片怎么处理（用户最关心）

**背景/教训**：Blogger 图片上传接口（`blogger/v3/blogs/{id}/images/upload`）在这个环境持续返回 **502**，不是权限不足，是沙箱到 Google 图片服务通道异常，**不要再尝试用 API 上传图片**，会浪费时间。

**GitHub 外链图的坑**：正文首图若用 GitHub 等外链，Blogger 不会自动生成分类/首页缩略图，分类页会显示 `1000px` 或 `not-available.jpg`；Related products 会出现 `No_Image` 占位。曾试过"正文最前面加隐藏 Blogger 托管封面"的办法，但会造成封面与轮播首图不一致，体验不好。

**最终确认的流程（以后新文章都这么做）**：
1. 代理写好文章 → 用 ImageGen 等生成/准备 5 张 1000×1000 轮播图（+ SaaS 正文长图）。
2. 代理把图片打包成 zip，放到 `/workspace/affiliate-blog/`，告诉用户"这些是 XX 文章的图片，请上传到 Blogger"。
3. 用户在 Blogger 后台**批量上传图片到 Blogger**，然后把上传后的图片 URL 或 HTML 贴给代理。
4. 代理**按文件名映射**，把正文里所有图片 URL 替换成 Blogger 托管 URL，保证 GitHub 外链清零。
5. 代理发布/更新文章，并验证：首页/分类缩略图、轮播首图一致性、页签切换、Related products 不缺图。

**结论**：以后想发布"完美版"（首页/分类缩略图正常），必须让用户在 Blogger 后台批量上传图片并把 URL 交回，代理按文件名替换。这是唯一稳定可行的路径。

---

## 6. 已解决的坑与对应做法（避免重复踩）

| 问题 | 做法 |
|------|------|
| 轮播空白 / 按钮不可见 | 严格套用基础模板的 `kc-review-data` + `kc-review-actions-data` + `#post-slider` 结构 |
| 双页签冲突（Zendrop） | 移除旧 `um-zendrop-tabs` 脚本/id 与原始 `.tabs` 的冲突，补文章内切换逻辑，再统一金色 CSS |
| 分类页 `1000px` / `not-available.jpg` | 正文所有图片换成 Blogger 托管 URL（见第 5 节） |
| Related products 缺图 | 在正文追加以下 CSS（只放正文内，不动主题）： |
| 轮播首图与封面不一致 | 用 Blogger 图后不再加隐藏封面，直接用第一张 Blogger 图做首图 |

Related products 缺图修复 CSS（放正文内）：
```css
#related-wrap .product-item:has(img[src*="No_Image"]){display:none!important;}
#related-wrap .product-image-link{height:auto!important;display:block!important;}
#related-wrap .product-image{width:100%!important;height:180px!important;object-fit:cover!important;}
```

原始模板片段里的错误要避免：`< img>`（有空格）、`</a >`、`IMAGE-URL-HERE`、重复链接、空链接——不要直接套用，以基础模板目录里的干净版本为准。

---

## 7. 模板与文件的获取方式（重要：电脑端是空工作区）

手机端沙箱里的 `/workspace/affiliate-blog/` 本地文件在电脑端**不存在**。所有基础模板、标准清单、交接摘要已上传到 **GitHub 公开仓库**，电脑端直接取用即可：

**仓库地址**：`https://github.com/qujianguo1/unpacksmarket-blog-assets`（公开，无需 token）

**取模板命令**（在电脑端工作区执行）：
```bash
git clone --depth 1 https://github.com/qujianguo1/unpacksmarket-blog-assets.git
# 模板在 templates/ 目录下：
#   templates/01-商品类基础模板-Levoit-Core-300S.html
#   templates/02-SaaS类基础模板-Shopify-vs-WooCommerce.html
#   templates/发布标准与检查清单.md
#   templates/项目交接摘要-发给电脑端WorkBuddy.md
```

**或者**直接用 WebFetch 读取公开 raw 链接：
`https://raw.githubusercontent.com/qujianguo1/unpacksmarket-blog-assets/main/templates/<文件名>`

- 图片素材也在这个仓库（根目录 + `articles/2026-12-20/`），做新文章时可直接引用。
- 如果电脑端没有 git，用 WebFetch 读 raw 链接即可，同样不需要授权。
- 以本摘要第 3、4 节的规则为准；模板只作结构参考，不要照搬示例商品文案。

---

## 8. 验证清单（发布后逐项确认）

- 轮播 5 张图、1000×1000、URL 返回 200、无 Base64
- 首页摘要在轮播后正确截断
- 上一张/下一张按钮可点，商品文章按钮始终可见
- Description / Specification 正常切换（Specification 默认隐藏）
- `og:image` 指向第一张轮播图
- 分类页卡片显示真实缩略图，无 `1000px / not-available.jpg`
- 联盟链接参数 `tag=syysdt-20` 正确
- 文末有联盟披露、Sources、核查日期、价格变动声明
- Related products 无 `No_Image`
- 桌面 + 手机布局都检查
- 第一个标签准确（Related products 依赖它）

---

## 9. 一句话交接

用户运营的是 Amazon 联盟测评站，规则已固化（见第 3、4 节）；以后做新文章按第 5 节图片流程走——**代理做文章和打包图片，用户在 Blogger 后台上传图片并回传 URL，代理按文件名替换后发布**；全程只改文章正文代码，**绝不动主题代码**；Blogger 临时授权不主动撤销，token 过期用户会给新的。
