# shuo-ren-hua（说人话）

一个让大模型解释难懂的技术概念时「不用公式、不靠幼稚故事、保留完整逻辑」的中文 Agent Skill。

平时跟 AI 说「没听懂，说人话」，它经常会编一个很幼稚的故事（像相亲、微信群修电脑、金鱼脑）。喜欢听比喻的人可能觉得顺耳，但真正的问题在于：为了强行通俗，模型常常把核心计算逻辑讲漏，甚至直接讲错，让你学到一个错的概念。反过来，如果你要它讲严谨一点，它又立刻甩满屏公式。

这个项目的起点来自 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills)（35 万星）里的 `/wait-what`。原版只有一句话，让模型按国际航空维修手册标准 **ASD-STE100** 重讲。实测中，把原版直接放进中文对话，三款主流模型都会直接切回英文，中文场景用不了；而且纯航空说明书偏干，像冷冰冰的数学步骤。

因此 `shuo-ren-hua` v2.0 结合认知科学与技术写作中三份一手标准，把「怎么真正学懂一个难概念」固化成可直接复用的 Skill，帮你省掉跟 AI 多轮追问的时间。

1. 具体性渐退（Concreteness Fading），出自 Fyfe 等人（2014，*Educational Psychology Review*）的系统综述。先拿一个真实最小例子走完核心流程，再逐步剥离表面细节，收束到通用机制，并讲清「去掉这个设计会出什么问题」。
2. 结构映射与类比失效边界，出自 Dedre Gentner（1983，*Cognitive Science*）的结构映射理论与 Shawn M. Glynn 的类比教学模型（Teaching-With-Analogies）。允许使用 1 个贴近日常的类比，但必须对齐内部因果关系，并且明文标出「这个类比在哪一步不成立」，防止把人带偏。
3. 航空维修手册式表达（ASD-STE100 中文化）。不堆复杂数学公式，保留 `token`、`softmax`、`Attention` 等业内通用英文术语不硬翻，优先用「主语 + 具体动作 + 结果」的短句。

## 安装与用法

### 1. 给 Agent 工具安装（Claude Code / Codex / Cursor / Antigravity）

```bash
npx skills add weiyuhsuo/shuo-ren-hua
```

也可以直接把本仓库的 [`SKILL.md`](./SKILL.md)（或 [`skills/shuo-ren-hua/SKILL.md`](./skills/shuo-ren-hua/SKILL.md)）复制到你的技能目录。对话里遇到模型讲得听不懂时，直接调用 `/shuo-ren-hua`。如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的词。

### 2. 网页端免装版（直接复制粘贴）

如果你平时在网页版 ChatGPT、Claude、Gemini、DeepSeek 或豆包里用，遇到看不懂的回复直接发这段话：

```text
等等，刚才这段我没听懂。请用中文重新讲一遍，目标是「不用公式也能真正听懂，同时不丢核心逻辑」：
1. 先用两三句短话交代背景，再拿一个真实的最小例子（比如一句 6 个字的真实句子）一步步走完核心计算过程，最后收束到通用机制，并说明去掉这个设计会出什么问题。
2. 如果用类比，只用 1 个贴近日常的类比（不要编相亲、童话、金鱼脑这类幼稚故事），并且必须明确指出「这个类比在哪一步不成立」。
3. 不要甩复杂数学公式，把每一步翻成具体动作；保留 token、softmax、Attention 等通用英文术语不要硬翻成生僻译名。
4. 一句只说一件事，拆掉长定语和客套话，不要开头复述规则。
```

## 三模型实测对比

测试问题是一句很常见、但很多人一直似懂非懂的短问：

> **Transformer 里的 Q、K、V 矩阵分别是什么东西？**

在统一 `medium` 推理档位下，让三款主流模型各生成一份默认首答，再基于同一份首答对比「直接喊说人话」与 `shuo-ren-hua` v2.0（原版 `/wait-what` 三家都会直接切回英文回答，下表不再重复列出）：

<table>
  <thead>
    <tr>
      <th>模型</th>
      <th>方式</th>
      <th align="center">复杂公式</th>
      <th>类比与失效边界</th>
      <th>真例子与设计理由</th>
      <th>核心逻辑是否完整</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3"><b>GPT-6.3-Astra</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>图书馆类比，未标边界</td>
      <td>有例句与分工说明，偏抽象</td>
      <td>逻辑完整，但新手门槛高</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>微信群修电脑，未标取值边界</td>
      <td>停在「重点关注」，没走完计算</td>
      <td>漏掉三组投影、缩放、softmax 和多个 V 相加</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code> v2</b></td>
      <td align="center"><b>无</b></td>
      <td><b>文档检索，明确标出「选一篇」与「混合多项」的失效边界</b></td>
      <td><b>用「小明说他很饿」四项逐个乘权重再相加，讲清为何分设三矩阵</b></td>
      <td><b>步骤完整，保留 <code>token</code> 等术语，主流程无硬错</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Claude Opus 5.5</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>图书馆类比，未标边界</td>
      <td>有例句，偏公式推导</td>
      <td>公式完整，文字把相似度直接当权重</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>开会与招聘，未标边界</td>
      <td>定性描述，没演示乘加</td>
      <td>易混淆参数矩阵与输出，漏掉点积、缩放和 softmax</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code> v2</b></td>
      <td align="center"><b>无</b></td>
      <td><b>图书馆，明确标出「混合」「标签来源」「双重角色」三处边界</b></td>
      <td><b>用猫的例句列四项再乘加，讲清分工</b></td>
      <td><b>核心步骤完整，保留 <code>token</code>（示意表数字小有不自洽）</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Gemini 4 Carbon</b></td>
      <td>默认首答</td>
      <td align="center">有</td>
      <td>检索类比，未标边界</td>
      <td>只提关系，未跑完整流程</td>
      <td>公式全，误把原始分数对称推到权重</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">无</td>
      <td>派对相亲，偏低幼且未标边界</td>
      <td>只取最高一项，未演示求和</td>
      <td>漏投影与归一化，错称共用向量就「只能关注自己」</td>
    </tr>
    <tr>
      <td><b><code>shuo-ren-hua</code> v2</b></td>
      <td align="center"><b>无</b></td>
      <td><b>资料库，明确标出「混合」与「动态投影」两处边界</b></td>
      <td><b>用杯子例句演示六项相加，讲清方向性</b></td>
      <td><b>双向可见下步骤完整，修正「只能看自己」错误</b></td>
    </tr>
  </tbody>
</table>

### 一组原话看清三步差别（GPT-6.3-Astra）

- **默认首答（太像教科书）**：
  > 根据注意力权重，对所有 token 的 V 进行加权求和。
- **直接喊「说人话」（漏掉核心计算）**：
  > 你只需要记住一句话：拿着 Q 去找匹配的 K，找到之后，取出对应的 V。
- **使用 `shuo-ren-hua` v2.0（真例子 + 无公式 + 不丢逻辑）**：
  > 模型分别取出：
  > - 「小」的 V，乘以 40%。
  > - 「明」的 V，乘以 45%。
  > - 「说」的 V，乘以 5%。
  > - 「他」的 V，乘以 10%。
  >
  > 然后，把这四串数字按位置加起来。得到的新数字串，就是这个注意力头为「他」算出的结果。

在 **Gemini 4 Carbon** 上，直接喊「说人话」会为了圆相亲比喻说出「`「它」字只能关注「它」字，「吃」字只能关注「吃」字`」的错误结论；换用 `shuo-ren-hua` v2.0 后，既去掉了相亲故事、修正了这个错误，也主动标出了资料库类比在「混合输出」和「动态投影」两处的失效边界。

## 参考文献与致谢

- Fyfe, E. R., McNeil, N. M., Son, J. Y., & Goldstone, R. L. (2014). Concreteness fading in mathematics and science instruction: A systematic review. *Educational Psychology Review*, 26(1), 9–25.
- Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170.
- Glynn, S. M. (1991). Explaining science concepts: A Teaching-with-Analogies Model. In S. M. Glynn, R. H. Yeany, & B. K. Britton (Eds.), *The Psychology of Learning Science* (pp. 219–240). Erlbaum.
- 感谢 Matt Pocock 开源的 [`mattpocock/skills`](https://github.com/mattpocock/skills) 提供的原始灵感。本仓库采用 MIT 协议开源，欢迎按自己的常用领域术语自由修改。
