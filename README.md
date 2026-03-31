# 🎭 恶毒嘲讽生成器 | Vicious Mockery Generator

> 这是一个想不出词骂人的吟游诗人逼着AI给她弄的悲愤之作。
>
> *Born from the fury of a bard who couldn't think of insults fast enough and forced an AI to build this.*

D&D 5e 吟游诗人「恶毒嘲讽 Vicious Mockery」随机生成器。模板组合式，不是固定列表随机抽——理论上可生成 **数十万条不重复嘲讽**。

A template-based combinatorial insult generator for the D&D 5e Bard cantrip *Vicious Mockery*. Unlike fixed-list generators, this combines word banks with sentence templates to produce **hundreds of thousands of unique insults**.

## ✨ 特性 | Features

- 🎲 **d20 判定** — 每次嘲讽附带骰子结果，nat 20 / nat 1 有特殊效果
- 🧩 **模板组合** — 18 句式模板 × 多组词库，排列组合远超固定列表
- 🌏 **中英双语** — 一键切换中文 / English
- 📋 **一键复制** — 点击即复制，跑团时直接粘贴
- ⌨️ **空格施法** — 按空格键快速生成
- 📱 **移动端适配** — 手机上也能骂人
- 🚀 **零依赖** — 纯 HTML/CSS/JS 单文件，无需构建

## 🎮 使用 | Usage

**在线使用：** [GitHub Pages 链接]

**本地使用：** 直接用浏览器打开 `index.html`。没了。就这么简单。

## 🗡️ 示例 | Examples

> "你的脚趾比沼泽巨怪的裤衩还发霉！"

> "我宁可亲吻一只腐烂的地精的腋下，也不想再听你唱歌！"

> "Your face is more putrid than a swamp troll's loincloth!"

> "Even a sewer rat would feel distinguished next to your elbows!"

## 🧱 工作原理 | How It Works

生成器使用**模板填槽**（template slot-filling）而非固定列表：

```
模板: "你的{身体部位}比{生物}的{物品}还{形容词}！"
        ↓           ↓        ↓          ↓
结果: "你的后脑勺比腐烂僵尸的尿布还溃烂！"
```

词库包含：身体部位、奇幻生物、恶心物品、负面形容词、正面形容词（反讽用）、恶心地点、动词等多个维度。每个槽位独立随机，组合数 = 各槽位词数的乘积。

## 📦 自定义词库 | Customization

打开 `index.html`，找到 `BANKS` 对象，直接编辑数组即可扩充词库：

```javascript
creatures: [
  "沼泽巨怪", "地精", "腐尸蛆虫",
  "你的新生物",  // ← 加在这里
],
```

加新模板也一样，用 `{bodyPart}` `{creature}` `{item}` `{adj}` `{adj2}` `{place}` `{verb}` `{verb2}` 作为占位符。

## 🤝 贡献 | Contributing

欢迎 PR！特别欢迎：

- 🆕 **新模板** — 越毒越好
- 📝 **新词库** — 发挥你的恶意想象力
- 🌍 **新语言** — 日语、韩语、法语…… 任何语言的吟游诗人都需要骂人
- 🐛 **Bug 修复** — 如果生成了语法不通的嘲讽

## 📜 许可 | License

[MIT](./LICENSE)

## 🎵 致谢 | Credits

灵感来源：每一个在跑团时想骂人但词穷的吟游诗人。

*Inspired by every bard player who froze mid-combat trying to think of an insult.*

---

<p align="center">
  <i>「你对射程内你所能看见的一个生物说出一句被精妙魔力点缀的侮辱词句。」</i><br>
  <sub>— 《玩家手册》, 恶毒嘲讽</sub>
</p>
