# EricLinkedin

Eric 的领英外贸 B2B 运营 Skill，覆盖主页、内容、互动、全网找精准客户、私信跟进和询盘复盘。可直接处理截图、原文和公开资料。内置 `prospecting` 找候选、`account-research` 核实工厂和岗位、匹配领英链接、交付名单的流程，单独安装本技能也能运行。

## 安装到 Codex

```sh
npx skills add https://github.com/Erictan88315/EricLinkedin --skill eric-linkedin -a codex -g
```

私有仓库需要 GitHub 访问权限。也可以用已授权的账号克隆本仓库，在仓库根目录运行 `npx skills add . --skill eric-linkedin -a codex -g`。

在 Codex 用 `$eric-linkedin` 调用，界面显示名为 **EricLinkedin**。

## 用法

- 用 `$eric-linkedin` 把这段自动铺纸过程写成英文领英帖，主要讲光伏玻璃为什么需要隔纸。
- 用 `$eric-linkedin` 全网搜 20 家土耳其可能用玻璃隔纸的工厂，给我公司和采购或包装负责人的领英地址，标出现用隔离材料的证据。
- 用 `$eric-linkedin` 查这家玻璃厂的工艺和近期动态，起草第一条私信。
- 用 `$eric-linkedin` 根据这周互动截图和线索表，给出下周选题和跟进顺序。

## 可选协作来源

| 上游仓库 | 可协作能力 |
| --- | --- |
| [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | 主页、内容计划、帖子、润色、评论与互动数据 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `prospecting` 与 `cold-email` |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | `account-research` |
| [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | `li-dm` |
| [flaqai/backlink_skills](https://github.com/flaqai/backlink_skills/tree/main/writer/linkedin-writer) | `linkedin-writer` 及父级 `writer` 资源 |

本仓库保存 EricLinkedin 自己的工作指引。可从表中查看上游源码及许可。
