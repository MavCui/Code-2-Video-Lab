![Code 2 Video Lab](docs/images/readme-cover.png)

# Code-2-Video-Lab

**中文** · [English](README.en.md) · [**进入展厅**](https://mavcui.github.io/Code-2-Video-Lab/)

**用代码生成画面，现在能做到哪一步？177 个条目，每一条都能查到出处。**

有人用三小时做出 83 秒的 three.js 短片，有人用代码写完一部 49 分钟的电影。这些作品散落在 GitHub 和 X 上，被反复转发之后，往往只剩下一个惊人的数字。这里把它们收进同一个展厅：看得到画面，查得到作者，也看得清哪些事没有人说明。

![177 个条目按行业和类型排列：艺术与实验 54，品牌与营销 28，游戏与互动 22，教育与科普 19，数据与工具 19，媒体与出版 15，空间与建筑 11，生活与消费 7，研究与模型 2](docs/images/figure-wall-zh.svg)

## 同一道题，两张账单

有人让两个模型各做一条 25 秒的火箭发射短片。[这篇精读](https://mavcui.github.io/Code-2-Video-Lab/studies/rocket-launch-cost/)记下了作者公布的数字：

| | Fable 5.2 | Opus 5.5 |
|---|---:|---:|
| 账单 | $23.45 | $10.35 |
| 耗时 | 32 分钟 | 24 分钟 |
| 是否含重试 | 未说明 | 未说明 |

最后一行和前两行一样重要。缺了它，$10.35 看起来像报价；有了它，你就知道这只是一次运行的记录。24 篇精读都会写明数字从哪里来，还缺什么。

<sub>数据来自[作者原帖](https://x.com/Bhavani_00007/status/2119902204320780676)，本站没有复现。</sub>

## 逛展厅

[![展厅首页：可按行业、类型和技术栈筛选](docs/images/home.jpg)](https://mavcui.github.io/Code-2-Video-Lab/)

- **选工具：** 先看 12 个开源项目，包括 Remotion、HyperFrames、OpenFilm 和 fframes，再看用同类工具做出的成片。
- **估成本：** 筛选“精读”，查看作者公布的花费、时长和 token 用量。
- **找灵感：** 100 个网页案例，点“在站内运行”就能直接滚动、点击和试玩。
- **看落地：** 10 个公司案例，包括 HeyGen、Digital Samba 和 GitHub Unwrapped。

![在案例页里直接运行原作者的网页](docs/images/case-embed.jpg)

## 我们怎么写

- **没跑过，就说没跑过。** 所有画面都来自原作者或官方素材。
- **谁说的，写清楚。** 作者自述、机器记录和第三方实测分开标注，本站的判断单独署名。
- **没说明的，不去猜。** 证据缺口直接写“未说明”。
- **不做排名。** 任务和计价方式不同，数字不能跨案例比较。
- **代码许可不等于媒体许可。** 两者分开登记。

其中一部分由脚本把关：缺少来源登记、预览文件不存在，或者项目条目声称“已实测”，网站就无法构建。

## 在本地运行

```bash
npm install
npm run dev        # http://localhost:4321
```

<details>
<summary><strong>构建与检查</strong></summary>

```bash
npm run check      # 发布前校验，包含外链检查
npm run build      # 校验并构建到 dist/
npm run preview    # 预览构建结果
```

没有网络时，用 `SKIP_LINK_PROBE=1 npm run build` 跳过外链检查。

| 检查内容 | 未通过时 |
|---|---|
| 必填字段、唯一 slug、行业与技术栈词表 | 停止构建 |
| 封面、缩略图和动态预览文件 | 停止构建 |
| 每段媒体的来源登记 | 停止构建 |
| 正文长度、相关条目、“实测”措辞 | 停止构建 |
| 第三方链接能否访问 | 写入 `reports/外链人工复核.md`，不停止构建 |

网站使用 Astro 5 和原生 CSS，输出纯静态文件，没有前端框架。

</details>

<details>
<summary><strong>新增一个条目</strong></summary>

1. 确认有对应的真实画面，并且能单独写清媒体的使用依据。
2. 在 `src/content/` 对应的目录里新建 `.md`，按 `src/content.config.ts` 填写字段。
3. 写正文：项目回答四个问题，案例写技术要点，作品写制作细节与边界，精读写制作过程与成本口径。
4. `npm run check` 通过后，把 `status` 从 `draft` 改为 `published`。

</details>

<details>
<summary><strong>目录结构</strong></summary>

```text
src/
  content/
    projects/    12 个项目，另有 1 个草稿
    cases/       100 个网页案例
    works/       31 个 AI 创作作品
    studies/     24 篇案例精读
    practice/    10 个公司落地案例
  pages/         展厅、五类详情页、关于页
  components/    统一卡片
  data/          行业、技术栈与类型词表
  styles/        全站样式
public/media/    243 个预览素材，其中 59 段视频
public/decision-report/  独立的选型报告
scripts/         校验与构建
docs/            收录说明、检查表与媒体登记
data/            内部核验底表，网站不使用
```

</details>

<details>
<summary><strong>部署</strong></summary>

**GitHub Pages**，也就是当前的线上地址：

```bash
npm run deploy:gh
```

这条命令会构建网站，给站内路径加上 `/Code-2-Video-Lab` 前缀，再推送到 `gh-pages` 分支。

**Vercel**：

```bash
npx vercel --prod
```

`vercel.json` 已经配置好。部署在根路径时，不要设置 `BASE_PATH`。

</details>

## 使用前请了解

- **网站内容以中文为主。** 英文只有 README 和[项目介绍](docs/INTRO.en.md)。
- **人工更新。** 最近一次整理是 2026-11-16。
- **素材授权尚未逐条确认。** 243 个预览素材目前都是署名并附原链接的介绍性引用，公开商用前需要联系权利方。
- **有一条原帖已失效。** 精读第 12 篇的原帖返回 404，页面上已注明。

## 许可

网站代码采用 [MIT](LICENSE)。文字分析的版权归本站，预览素材的版权归原作者，**两者都不在 MIT 范围内**。感谢每一位公开作品和制作过程的创作者。

更多：[项目介绍](docs/INTRO.md) · [收录与分类](docs/首批项目选择说明.md) · [精读说明](docs/精读说明.md) · [媒体与许可登记](docs/媒体与许可登记.md) · [发布检查表](docs/发布检查表.md) · [页面验收清单](docs/页面验收清单.md)
