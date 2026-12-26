# 自由行图文攻略

把已订行程、收藏笔记和原图整理成中文自由行攻略。包括按天的走法、交通和预约、沿途吃住、风景与人像机位，以及天气或晚点时的替代路线。支持制作全程与每日路线图，也可按要求导出带导航的 PDF。

## 在 Codex 中使用

把仓库放到个人技能目录，文件夹名保持为 `field-travel-guide`。在终端可运行：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/VaIOReTto1/field-travel-guide.git ~/.agents/skills/field-travel-guide
```

已有同名目录时，将仓库文件同步到你实际使用的技能目录。随后在 Codex 输入：

> 用 $field-travel-guide 整理这次旅行，按天列出路线、往返交通、餐馆和拍照机位。

附上旅行日期、出发地、人数、已有订单和最新行程。若只改一天或只导出、压缩，直接注明范围。小红书查阅取决于当前环境的访问能力，攻略会区分已读笔记、访问受限的来源和官方核验。

- [SKILL.md](SKILL.md) 规定行程研究、排版和交付流程。
- [agents/openai.yaml](agents/openai.yaml) 配置技能名称、简介和示例提示。
- [版式与模板](references/layout-and-templates.md) 提供总览、订票、逐日对照和索引结构。
