<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="fizz-proof-post：让 AI 写的干货帖拿证据说话">
</p>

让 AI 帮你写的干货帖，最先露馅的不是 AI 味，是证据：论点全靠形容词撑着，没有一个数字、没有一张前后对比、没有一份过程记录。读者信不过，收藏和转发就不会来。fizz-proof-post 给 AI Agent 一套硬标准：**故事管代入，proof 管可信**——每个关键论点必须钉上一颗可验证的证据钉子，缺任何一件证据就是没写完。

## 写出来有什么不同

| 直接让 AI 写干货 | 用 fizz-proof-post |
| --- | --- |
| 「效率大大提升，体验非常好」 | 「批处理 200 张图从 40 分钟降到 6 分钟（脚本日志在案）」 |
| 只说「变好了」，没有对比 | 改前 40 分钟 + 手动七步 → 改后 6 分钟 + 一条命令 |
| 数据来路不明，图表无出处 | 每个数字带测量口径，每张图注「来源 + 抓取方式 + 日期」 |
| 「有网友说很好用」（编的） | 引用真实评论区原话并标注出处；没有就删，禁编 |

## 它怎么工作

1. **盘证据存量**：拿到选题或初稿，先列证据清单——要立住的论点有哪几个、手上有什么证据。有初稿就扫出所有「裸论点」；只有选题就先向用户要料（数据 / 前后状态 / 过程记录 / 用户原话），不动笔。
2. **逐点钉钉子**：按四件证据逐项补——证句说话、真实前后对比、数据与过程记录（带口径带图注）、真实用户原话当弹药。
3. **成稿与自检**：证据钉回故事骨架（不改叙事顺序，只补可信度），逐条过交付自检：钉子全配 / 对比在案 / 口径齐全 / 图有来源 / 原话真实 / 零编造。

## 安装

**让 Agent 安装**：把下面这句话发给你的 AI Agent。

```text
请帮我安装这个 Skill：https://github.com/Fizz0x11/fizz-proof-post
```

**命令安装**：

```bash
npx skills add Fizz0x11/fizz-proof-post
```

**手动安装**：把 `skills/fizz-proof-post/` 复制到你的 Agent 读取 Skill 的目录，例如：

```bash
git clone https://github.com/Fizz0x11/fizz-proof-post.git
cp -R fizz-proof-post/skills/fizz-proof-post ~/.claude/skills/fizz-proof-post
```

## 兼容性与边界

- **兼容性**：支持读取 `SKILL.md` 的 AI Agent，如 Claude Code、Codex。纯写作流程说明，没有脚本，不依赖任何其他软件。
- **配置**：无需配置，不需要密钥。
- **数据**：不调用任何外部服务。你的素材和成稿保存在本地，会不会发给模型服务商取决于你用的 Agent 本身。
- **适用边界**：经验分享、干货教程、测评、复盘、引流帖。虚构故事、品牌文案、纯资料整理用不上这一套。

## 使用

```text
用 fizz-proof-post 帮我把这篇工具测评过一遍，补齐所有裸论点的证据。
```

```text
我想写一篇「我用 AI 自动化了周报」的分享，先按 fizz-proof-post 盘一下我手上有哪些证据。
```

```text
这篇帖子的数据看着像编的，用 fizz-proof-post 的自检清单逐条查一遍，标出必须删掉或补证据的地方。
```

## 和其他 Skill 的分工

| 你要做的事 | 用哪个 |
| --- | --- |
| 从零写一篇有自己观点的内容（AI 采访你） | [oil-write](https://github.com/oil-oil/oil-write) |
| 成稿之后润色句子、去 AI 味 | [oil-tone](https://github.com/oil-oil/oil-tone) |
| 让干货帖的证据过得了读者这一关 | **fizz-proof-post** |

oil-write 解决「句子像不像你写的」，fizz-proof-post 解决「读者信不信你说的」——两件事正好互补：先用 oil-write 采访成文，再用 fizz-proof-post 钉证据，两步都过，帖子才既有人味又立得住。

## 仓库结构

```text
fizz-proof-post/
├── skills/fizz-proof-post/
│   ├── SKILL.md                     # 主文件：目标、三条底线、三步工作流
│   └── references/
│       └── evidence-playbook.md     # 四件证据逐件打法 + 交付前自检清单
├── examples/
│   └── before-after-demo.md         # 一篇帖子钉证据前后的完整对照
└── assets/hero.svg
```

## License

[MIT](./LICENSE)
